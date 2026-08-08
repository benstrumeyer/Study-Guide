Slos And Alerting. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/slos-and-alerting/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/slos-and-alerting/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/slos-and-alerting/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/slos-and-alerting/high-level-lesson.md)
5. [Reliability Is A Number](https://github.com/benstrumeyer/Study-Guide/blob/main/slos-and-alerting/lessons/L01-reliability-is-a-number.md)
6. [Sli Slo Sla](https://github.com/benstrumeyer/Study-Guide/blob/main/slos-and-alerting/lessons/L02-sli-slo-sla.md)
7. [Writing A Good Sli](https://github.com/benstrumeyer/Study-Guide/blob/main/slos-and-alerting/lessons/L03-writing-a-good-sli.md)
8. [Target And Window](https://github.com/benstrumeyer/Study-Guide/blob/main/slos-and-alerting/lessons/L04-target-and-window.md)
9. [The Error Budget](https://github.com/benstrumeyer/Study-Guide/blob/main/slos-and-alerting/lessons/L05-the-error-budget.md)
10. [Error Budget Policy](https://github.com/benstrumeyer/Study-Guide/blob/main/slos-and-alerting/lessons/L06-error-budget-policy.md)
11. [Symptoms Not Causes](https://github.com/benstrumeyer/Study-Guide/blob/main/slos-and-alerting/lessons/L07-symptoms-not-causes.md)
12. [Burn Rate Alerting](https://github.com/benstrumeyer/Study-Guide/blob/main/slos-and-alerting/lessons/L08-burn-rate-alerting.md)
13. [Oncall Runbooks Dashboards](https://github.com/benstrumeyer/Study-Guide/blob/main/slos-and-alerting/lessons/L09-oncall-runbooks-dashboards.md)
14. [Reliability Program](https://github.com/benstrumeyer/Study-Guide/blob/main/slos-and-alerting/lessons/L10-reliability-program.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/slos-and-alerting/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/slos-and-alerting/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/slos-and-alerting/dictionary.md)


Part 1. Index.

SLOs, Error Budgets & Alerting, What To Do When the Numbers Move.
Perfect reliability is impossible and undesirable; the whole job is deciding how good is good enough, measuring it from the user's side, spending the gap as a budget, and waking a human only when a human is the only thing that can help.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: reliability is a number, not a vibe
L02: sli, slo, sla, three words that are not synonyms
L03: writing an sli that measures the user's experience
L04: choosing a target and sizing the window
L05: the error budget: unreliability you're allowed to spend
L06: error budget policy: making the budget have teeth
L07: alerting on symptoms, not causes
L08: burn rate alerting on the error budget
L09: on call, runbooks, and dashboards that answer questions
L10: composing a reliability program that funds itself


Part 2. Rubric.

SLOs, Error Budgets & Alerting, What To Do When the Numbers Move.

Self Assessment Rubric (1, 10).

Rate yourself by what you can do on demand, with a real service and a real pager in front of you, not by what you've read or could reconstruct after an afternoon with the SRE books. These levels are capability anchors, not a reading list. The whole subject is one idea seen from ten angles: you cannot make a system perfectly reliable, so you must decide how reliable it needs to be, measure that honestly from the user's point of view, and spend the gap between perfect and good enough as a budget, funding velocity when you're healthy and slamming the brakes when you're not, while waking a human only for the things a human must actually handle. Be honest about where you operate; inflating your score just means you'll keep paging people for disk usage graphs while real users quietly suffer.


Part 3. Concepts.

SLOs, Error Budgets & Alerting, What To Do When the Numbers Move.

A guided ladder from "is the service up?" all the way to running a reliability program that funds its own velocity. Each rung names the concept cluster, orients you to the core ideas, and ends in a concrete handle, a small artifact that forces you to do the reasoning rather than nod along. Work them in order: every rung leans on the vocabulary and the hard truths established below it. The single thread running through all ten is this, perfect reliability is impossible and undesirable, so the entire job is to decide how good is good enough, measure it from the user's side, spend the gap as a budget, and wake a human only when a human is the only thing that can help.

Rung 1, Beginner Reliability Is a Number, Not a Vibe.

Cluster: Why "up or down" is the wrong frame

Ask a fresh engineer "is the service up?" and they'll check whether the homepage loads from their laptop. But a real distributed service is never cleanly up or down. At any instant it's serving most users fine, returning errors to a few, and crawling for a handful behind a slow database shard in one region. "Up" is a comforting binary draped over a fundamentally analog reality. The honest question is not whether it works but what fraction of the things users tried actually worked, successful requests over total requests, good page loads over total page loads. Reliability is a ratio, and once you see it that way, the whole field opens up: you can have 99.9% of it, you can measure it, you can set a target for it, and you can fall short of it without the site being "down."

The second half of the lesson is that 100% is the wrong target, not just hard, but wrong. The cost of each additional nine grows roughly exponentially, while the user's ability to perceive the improvement vanishes: nobody can tell 99.99% from 100%, especially since their own flaky wifi and overloaded phone inject more failure than your backend does. Chasing perfection burns money and engineering time that would help users more if spent on features. So the goal is never "make it perfect"; it's "make it as reliable as users actually need, and not one expensive nine more." That single reframe, reliability as a tunable number with a cost, is the foundation everything else is built on.

Handle: Pick one service or app you know. Write a half page note that (1) states why "is it up?" fails to capture its real reliability, (2) proposes a ratio based definition of "working" for it (good things over total things, in plain words), and (3) argues in two sentences why 100% would be the wrong target for it specifically.

Rung 2, Beginner SLI, SLO, SLA, Three Words That Are Not Synonyms.

Cluster: The vocabulary that makes the rest possible

These three acronyms get used interchangeably by people who should know better, and the confusion is fatal because they live at three different layers. An SLI, a Service Level Indicator, is a measurement, the actual number coming off your system, like "the proportion of requests served successfully in under 300 milliseconds." It's a fact about reality. An SLO, a Service Level Objective, is a target you choose for that indicator over a defined window, "99.9% of those requests, measured over the trailing 28 days." It's a decision, an internal goal you hold yourself to. An SLA, a Service Level Agreement, is a contract with a customer that carries consequences, refunds, service credits, a breach clause, if you miss it. It's a promise with money attached.

The relationship between them is the whole point. You measure the SLI, you aim at the SLO, and you promise the SLA, and the SLA is always set looser than the SLO. If you can internally hit 99.9% (your SLO), you promise the customer maybe 99.5% (your SLA), so that a bad week erodes your internal goal long before it breaches a contract that costs you money or trust. Promising customers exactly what you can barely achieve is how you end up paying out credits every quarter. And an SLA with no tighter internal SLO behind it is flying blind: you'll only learn you're about to breach when you've already breached. Getting these three straight, and getting their ordering right, is the literacy test for everything downstream.

Handle: For one concrete service, write all three for the same dimension of reliability: the SLI (the precise measurement), the SLO (your internal target and window), and the SLA (the looser external promise and its consequence). Add one sentence explaining why your SLA number sits below your SLO number.

Rung 3, Novice Writing an SLI That Measures the User's Experience.

Cluster: Turning a wish into a measurable specification

"The service should be fast and reliable" is a feeling, not an SLI. The work of this rung is to compress that feeling into a specification precise enough that two engineers computing it from the same logs get the same number. Every good SLI has the same skeleton: a ratio of good events to valid events. So you must define, exactly, three things. What is an event (one HTTP request? one page load? one batch job run?). What makes an event good (status code 200, 299 and served in under 300 ms? the answer was correct? the data was less than five minutes stale?). And what is the valid set you divide by, which events count at all (you exclude load balancer health checks, requests the client cancelled, and traffic that isn't really user traffic, because including them lies in both directions).

The classic SLI categories give you a menu: availability (did the request succeed?), latency (was it fast enough?), correctness (was the answer right?), freshness (how stale is the data?), throughput (is the pipe wide enough?), and durability (did we lose the data?). Most services need two or three of these, not all six. Two truths sharpen the spec. First, latency must be a percentile, never a mean, the average can be a comfortable 80 ms while your p99 is a brutal 4 seconds, and it's the slow tail where your most frustrated, often most valuable, users actually live. Second, the vantage point changes the truth: measured at the load balancer you miss the network and the client; measured with real user monitoring in the browser you capture what the human actually felt but add noise. You choose the vantage point deliberately, knowing what each one hides.

Handle: Write a complete SLI specification for one user journey, in this exact form: event definition, "good" criteria (with concrete thresholds and status codes), "valid" set (what's included and explicitly excluded), the percentile if it's a latency SLI, and the measurement vantage point. One paragraph. It must be precise enough that someone else could compute the number from your logs.

Rung 4, Novice Choosing a Target and Sizing the Window.

Cluster: Picking a number you can defend

Now you have an SLI; what target do you set for it? The wrong move is to pick a round, aspirational number, "let's say four nines", because it sounds impressive. The right move is to start from measured reality: instrument the SLI, watch it for a few weeks, see where it actually sits, and set the SLO at or just below current sustained performance. This does two things. It gives you a target you're already meeting (so the budget is real, not perpetually blown from day one), and it lets you tighten over time as you earn it, which is far healthier than promising a number you can't hit and being underwater forever. A target should be a commitment you can keep this quarter, not a billboard.

The window, the time span over which you evaluate the SLO, is the other lever, and it quietly shapes behavior. A short window (say a few days) reacts quickly and resets quickly: one bad afternoon dominates it, then it forgives fast. A long window (28 or 30 days, often chosen to match a billing cycle) is stable and resistant to noise, but it also means a single bad day lingers in the math for a month, and it forgives slowly. Rolling windows (always "the last 28 days") give continuous evaluation; calendar windows (this month, resetting on the 1st) align with business reporting but create a perverse incentive to coast at month end once the budget's spent. Whichever you pick, you should be able to translate the target into the concrete failure it permits, "99.9% over 28 days" is roughly 40 minutes of total badness a month, and then sanity check: can the business survive that, and can the team realistically achieve it?

Handle: For your SLI from Rung 3, choose an SLO target and a window, and justify both in writing: state the measured baseline you're anchoring to, the window length and whether it's rolling or calendar (with the incentive consequence), and translate the target into the concrete amount of allowed failure it implies over that window. End with one sentence on whether that amount is survivable.

Rung 5, Intermediate The Error Budget: Unreliability You're Allowed to Spend.

Cluster: The reframe that turns a target into a currency

Here is the conceptual hinge of the entire discipline, and it's deceptively simple. If your SLO is 99.9%, then the remaining 0.1% is not a forbidden zone, it's a budget. It's the amount of failure you are explicitly allowed to incur over the window before anyone should be alarmed. Flip the SLO and you get the error budget: 100% minus the objective, expressed as a quantity of bad events or minutes of downtime. For a service handling ten million requests in the window, a 99.9% SLO means an error budget of ten thousand failed requests. That budget is a real, countable thing you can watch deplete in a dashboard.

The power of the reframe is what it does to decision making. Reliability and velocity are usually framed as enemies, developers want to ship, operators want stability, but the error budget converts that fight into accounting. Budget remaining is permission to take risk. When you have lots of budget left, you ship aggressively, run the risky migration, do the chaos experiment, because you can afford a little failure. When the budget is nearly spent, you slow down and protect what's left. A single bad deploy might burn a week's budget in ten minutes, and that's fine if you had the budget, that's literally what it's for. The skill is to stop treating every incident as equally catastrophic and start asking the only two questions that matter: how much of the budget did that cost, and how much is left? That turns reliability from a source of anxiety into a managed resource.

Handle: For your SLO from Rung 4, compute the error budget two ways: as an absolute count of allowed bad events over the window (using a realistic traffic volume), and as an equivalent amount of downtime/minutes. Then write a short paragraph describing one risky thing you'd happily do with a full budget and would refuse with an empty one, making the "budget = permission to take risk" idea concrete.

Rung 6, Intermediate Error Budget Policy: Making the Budget Have Teeth.

Cluster: Pre agreed rules so the number actually governs behavior

An error budget that everyone admires but no one acts on is theater. The thing that gives it force is an error budget policy: a short, written document, agreed by both engineering and the product/business side in advance, that says exactly what happens as the budget depletes. The "in advance" is non negotiable, and the reason is human nature. In the calm of a planning meeting, both sides can agree that "if we blow the budget, features pause until we're stable." In the heat of a live outage with a launch deadline looming, no one can negotiate that fairly, the loudest or most senior voice wins, and the budget becomes meaningless. You write the rules before you need them, precisely so the rules can be enforced when you do.

A workable policy is tiered. Budget healthy (plenty remaining): teams ship freely, take normal risks. Budget low (a defined threshold consumed): risky changes get extra review, the on call load gets scrutiny, reliability work gets prioritized into the next sprint. Budget exhausted (SLO breached for the window): a feature freeze, no new features ship, engineering effort goes entirely to reliability until the service is comfortably back in the black. This is the mechanism that finally dissolves the ancient dev versus ops war, because the decision is no longer "whose opinion wins" but "what does the shared number say." Two refinements make it real: an explicit escape hatch for genuine emergencies (a security fix ships even during a freeze), and a named owner with the authority to actually enforce the freeze, because a policy nobody enforces is back to theater.

Handle: Draft a one page error budget policy for your service. Include at least three tiers (healthy / low / exhausted) with the specific consumption thresholds that trigger each and the concrete actions each tier mandates, the named owner who enforces it, and the emergency escape hatch. Write the one sentence you'd use to get a skeptical product lead to sign it before the next incident.

Rung 7, Advanced Alerting on Symptoms, Not Causes.

Cluster: Paging humans for user pain, diagnosing with everything else

With budgets and policy in place, the question becomes: when do we actually wake someone up? The defining discipline here is the split between symptom based and cause based signals. A symptom is the user hurting right now, the SLI is being violated, requests are failing, the page is slow. A cause is a machine internal condition, CPU is pegged, a queue is backing up, a disk is 90% full. The rule that prevents most operational misery is: page humans on symptoms, use causes for diagnosis. High CPU is not a reason to wake someone at 3 a.m., if the SLI is fine, who cares? It becomes interesting only as a clue after a symptom alert tells you users are hurting. Alerting on causes is how you end up paged for a disk that would've been fine, while a subtle latency regression that's actually frustrating users slips by because no single machine looked unhealthy.

Every alert that pages a human should pass four tests: it is urgent (needs action now, not next week), actionable (there's something a human can do), requires human judgment (if a script could fix it, automate it instead of paging), and reflects real user impact. Anything failing those tests is not a page, it's a ticket, a dashboard panel, or a deletion. The failure mode this guards against is alert fatigue: when the pager cries wolf a dozen times a night for things that didn't matter, responders are trained to swipe it away half asleep, and the one page that genuinely mattered gets the same dismissive swipe. A noisy alert set is not just annoying; it actively destroys your ability to respond to real incidents. The advanced skill is auditing an existing pile of alerts and ruthlessly cutting it, demoting, merging, and deleting until every remaining page earns its interruption.

Handle: Take a real or realistic alert set (at least six alerts) and classify each as symptom based or cause based. For each, decide: keep as a page, demote to a ticket/dashboard, or delete, and justify the call against the four properties (urgent, actionable, judgment, user impact). End with the single symptom based page you'd keep if you were allowed only one.

Rung 8, Advanced Burn Rate Alerting on the Error Budget.

Cluster: Alerting on how fast you're spending, not a fixed line

A fixed error rate threshold ("page if error rate exceeds 2%") is a blunt instrument: it fires the same whether you're in mild trouble or catastrophic trouble, and it can't tell a brief harmless blip from a slow, grinding erosion. The superior tool is the burn rate, the speed at which you are consuming the error budget, expressed as a multiplier. A burn rate of 1 no means you're spending the budget at exactly the pace that would exhaust it precisely at the end of the window, sustainable, by definition. A burn rate of 10 no means you're spending ten times too fast and will be broke in a tenth of the window. Alerting on burn rate ties the page directly to how much trouble you're actually in, which is exactly what you want a human woken for.

The mature pattern is multi window, multi burn rate alerting. You run more than one alert in parallel. A fast burn alert watches a short window (minutes) for a very high burn rate (say tens of times normal) and pages immediately, this catches the catastrophic spike, the bad deploy eating the budget in real time. A slow burn alert watches a long window (hours) for a modest but sustained burn rate, this catches the quiet, persistent leak that a single threshold would never notice because at any given minute it looks almost fine, yet over hours it's draining you dry. The design tradeoff you're balancing is a three way tension between detection time (how fast you're told), budget consumed before notification (how much damage before you act), and false alarm rate (how often you're woken for nothing). Tighter, faster alerts catch more but cry wolf more; the multi window approach lets you get fast response to real emergencies and quiet patience for noise, by requiring the short window to confirm what the long window suspects.

Handle: Design a multi window, multi burn rate alert scheme for your SLO. Specify at least two alerts: for each, give the burn rate multiplier, the window length(s), whether it pages or just tickets, and, in plain words, what real world failure that alert is meant to catch. Add a paragraph naming the detection time / budget consumed / false alarm tradeoff your choices make.

Rung 9, Expert On Call, Runbooks, and Dashboards That Answer Questions.

Cluster: The human and operational layer that turns a page into a fix

A perfect alert that pages the right person about real user pain is still useless if that person, jolted awake, has no idea what the alert means or where to start. This rung builds the human layer so a page leads to a calm, fast resolution instead of a panicked archaeology dig. On call must be humane or it self destructs: a sustainable rotation, explicit escalation paths to a secondary and beyond, follow the sun or sane handoffs so nobody's woken every night, real compensation, and, critically, a hard cap on pages per shift that you treat as a reliability bug when exceeded. If on call is being paged ten times a night, that's not a tough rotation; it's a broken system, and the fix is fewer/better alerts (Rungs 7, 8), not a tougher human.

Two artifacts make the page survivable. A runbook is the document the responder opens when the alert fires: what this alert actually means, how to confirm there's real impact, the first few diagnostic steps, the known mitigations (restart this, fail over to that, roll back the deploy), and exactly when to escalate. A page without a runbook is a half finished alert, you've decided to wake someone but not told them what to do. And dashboards that answer questions, not dashboards that display every metric: a good dashboard is built top down to answer "are users in trouble, and if so, where?", SLIs and budget burn at the top, then the handful of likely causes one layer down, so a responder reads it like a decision tree instead of squinting at a wall of two hundred graphs. Wrapping it all is the blameless postmortem: after an incident, you analyze what happened without hunting for someone to punish, and you feed the lessons back into the SLOs, the alerts, the runbooks, and the dashboards, so the system gets measurably smarter after every failure instead of just accumulating scar tissue.

Handle: Produce three linked artifacts for one alert from Rung 8: (1) a short on call expectation note (rotation shape, escalation, the per shift page cap you'd treat as a bug); (2) a runbook for that specific alert (meaning, confirm impact step, first diagnostics, known mitigations, escalation trigger); and (3) a sketch of the top down dashboard layout a responder would open, what's at the top, what's one layer down, and the question each section answers.

Rung 10, Master Composing a Reliability Program That Funds Itself.

Cluster: Synthesis, making every piece reinforce the others

The final rung isn't a new technique; it's the judgment to assemble everything below into one coherent program where the choices reinforce each other instead of working at cross purposes. The recurring failure is a setup that's locally sensible and globally incoherent: a beautifully precise SLI nobody set a target for; an SLO with no error budget anyone watches; a budget with no policy, so blowing it changes nothing; gorgeous burn rate alerts pointing at no runbook, paging an on call rotation already numb from cause based noise. Coherence means the SLI measures what users feel, the target comes from data, the budget is computed from the target, the policy gives the budget teeth, the alerts watch the budget burning, the runbooks tell on call what the alerts mean, and the postmortems feed all of it back. Each piece is load bearing for the next.

The master move is two fold. First, scope: decide which services even deserve this machinery. A critical user facing payment path needs the full program; an internal batch job that's fine to rerun tomorrow does not, and forcing SLOs onto everything just dilutes attention and breeds the very alert fatigue you're trying to kill. You set different rigor for user facing versus internal dependencies and you're explicit about it. Second, defense to the business: you can sit across from a skeptical VP and explain, in their language, exactly what reliability the company is buying (the target, and what it costs in engineering time and infrastructure), what it is deliberately not buying (the expensive extra nines users can't perceive), and how the error budget converts that decision into the daily behavior of every engineer, shipping fast when healthy, freezing when not. You treat reliability as a product feature with a price and a budget, not as an absolute or a moral virtue, and you can show the numbers that prove the trade is sound. That's the difference between having SLOs and running a reliability program.

Handle: Produce an end to end "reliability program dossier" for a non trivial product of your choice. It must contain: which services get SLOs and which deliberately don't (with the reasoning); for each in scope service, its SLI spec, SLO target and window, computed error budget, and a tier of its budget policy; the symptom based burn rate alert scheme and the on call/runbook/dashboard layer that backs it; and a 3, 4 paragraph plain English defense you could deliver to a skeptical VP, what reliability the business is buying, what it's deliberately not buying, and how the budget turns that into daily engineering behavior.


Part 4. High Level Lesson.

SLOs, Error Budgets & Alerting, What To Do When the Numbers Move.

Reliability engineering answers one question at ten levels of depth: since perfect reliability is impossible and not even desirable, how do you decide how good is good enough, measure that honestly from the user's side, spend the gap as a budget, and wake a human only when a human is truly needed? By the end of this lesson you'll be able to reframe any service's uptime as a measurable ratio, write precise SLIs, set defensible SLO targets and windows, compute and spend an error budget, write a policy that gives that budget teeth, design alerting that pages on symptoms instead of noise, build burn rate alerts that catch both spikes and slow leaks, stand up a humane on call/runbook/dashboard layer, and finally assemble all of it into a reliability program you can defend to a skeptical executive. Each level leans on the vocabulary and hard truths of the ones below it, work through them in order.

How to use this lesson: Read it top to bottom once for the whole arc, then treat each level as something you can be quizzed on aloud, the "Teaching" sections carry the substance; the "Prove it" lines are hands on exercises you can talk through rather than write. Ask to go deeper on any level's mechanisms, pitfalls, or worked numbers at any time.

The 10 Level Map.

Level 1, Reliability Is a Number, Not a Vibe.

Capability: See reliability as a ratio, not a binary; know why 100% is the wrong target.

Concepts in this level's cluster: the fundamental ratio (good events / total events), why "is it up?" fails, the analog reality behind the binary status page, number of nines arithmetic, and the case against 100%.

Teaching

Ask "is the service up?" and you get a comforting lie. A real distributed system is never cleanly up or down, at any instant it's serving most users fine, erroring for a few, and crawling for a handful behind a slow shard or distant region. Different users hit different infrastructure, different network conditions, and different code paths; failures are rarely total, they're partial and localized. The honest question replaces "is it up?" with "what fraction of the things users tried actually worked?" That fraction, good events divided by total events, is the entire foundation of the field. Everything downstream is elaboration on this one ratio.

"Up or down" checks (ping the homepage, check CPU, check that the process is running) are all diagnostic signals, but none of them measures reliability as the user experiences it: a homepage ping hits your fastest path and a monitoring agent's local network, not a user on a distant, degraded replica; CPU tells you about strain, not whether requests succeed; a running process says nothing about whether it's serving correct responses.

Once you accept reliability is a continuous, measurable ratio, the second half of the lesson lands: 100% is the wrong target, not just unreachable but actively undesirable. The cost of each additional "nine" grows roughly exponentially, going from three nines to four nines is a ten fold reduction in failure rate, and four to five nines repeats that lift, while the user's ability to perceive the improvement below a certain point vanishes entirely. Their own flaky wifi, crashing browser, and overloaded phone already inject more failure into their experience than your backend could ever remove. Chasing the sixth nine also forbids planned maintenance, and it burns engineering hours that would help users more if spent on features, an opportunity cost hidden inside every extra nine. "Number of nines" (99% = two nines, 99.9% = three, 99.99% = four) is useful shorthand, but the target should be set by what users actually need and can perceive, not by how impressive the digits sound. The mental model to adopt: reliability is a tunable, costed number, spend just enough to satisfy users, and treat every nine past that as a tax on the roadmap.

Prove it: Pick a service you know. Write a half page note: (1) why "is it up?" fails to capture its real reliability, (2) a ratio based definition of "working" for it in plain words, (3) two sentences on why 100% would be the wrong target for it specifically.

Level 2, SLI, SLO, SLA: Three Words That Are Not Synonyms.

Capability: Cleanly define and order the three terms; explain why the SLA sits below the SLO.

Concepts in this level's cluster: SLI as measurement, SLO as chosen internal target + window, SLA as external contract with consequences, the measure becomes aim becomes promise ordering, and the headroom argument for why SLA SLO.

Teaching

These three acronyms get used interchangeably by people who should know better, and the confusion is fatal because they sit at three different layers of reality. Think of a thermostat: the thermometer reading is a fact you didn't choose, that's the SLI (Service Level Indicator), a measurement like "the proportion of requests served in under 300ms," computed as good events over valid events, from a real system, at a real vantage point. The thermostat setting is a decision you made, that's the SLO (Service Level Objective): an internal target for that SLI over a defined window, e.g. "99.9% over 28 days." Nobody sues you for missing an SLO; it triggers internal process, not legal consequence. The lease clause promising a minimum temperature with a rent credit penalty is the SLA (Service Level Agreement): an external contract, usually with a paying customer, that carries named consequences, credits, refunds, breach clauses, when violated.

The ordering is: measure the SLI, aim at the SLO, promise the SLA, and the SLA is always set looser than the SLO. This isn't dishonesty toward customers; it's engineering prudence. If your SLO is 99.9% and your SLA is also 99.9%, a single bad week simultaneously blows your internal target and breaches a paying contract, no warning layer, no time to communicate proactively with affected customers. Set the SLA meaningfully below the SLO (a common approach: look at your worst historical month and set the SLA below even that), and you get headroom, space in which real variance can happen without becoming a financial or legal event. The single most common trap is an SLA with no SLO behind it: sales promises "99.9% uptime" in a contract with no internal monitoring, error budget, or target backing it up. The first time a customer asks for a credit, engineering scrambles to reconstruct uptime from raw logs and can't even agree what the number means. The SLO's error budget is supposed to be the early warning system that lets you see an SLA breach coming before it happens, an SLA with no SLO is flying blind over a real financial obligation.

Not every service needs an SLA, internal, non customer facing services typically have SLIs and SLOs but no external contract, and that's correct; SLAs make sense where a paying customer has leverage to enforce a promise.

Prove it: For one service, write all three for the same dimension: the SLI (precise measurement), the SLO (internal target + window), the SLA (looser external promise + consequence), plus one sentence on why the SLA sits below the SLO.

Level 3, Writing an SLI That Measures the User's Experience.

Capability: Turn a vague reliability wish into a precise, computable SLI spec.

Concepts in this level's cluster: event / good / valid, the six SLI categories (availability, latency, correctness, freshness, throughput, durability), percentile vs. mean and the long tail, and measurement vantage point.

Teaching

"The service should be fast and reliable" is a feeling. An SLI is a rule precise enough that two engineers, given the same raw logs, compute the same number independently, like a soccer referee's exact, pre agreed line rule rather than a vibe about whether the shot "looked good." Every SLI reduces to good events over valid events, and the precision lives entirely in how carefully you define both halves.

Event: the smallest unit of user interaction a user would notice failing, one HTTP request, one page load, one job run, not a big aggregate like "a session," which hides the granularity needed for diagnosis and must be countable from data you actually have.

Good: concrete, testable criteria, never a feeling. For status: which codes count (2xx generally good, 5xx generally bad, 3xx/4xx need explicit decisions). For latency: a percentile, never a mean, this is one of the most important ideas in the whole discipline. A mean of 445ms can hide a distribution where 900 of 1,000 requests took 50ms and 100 took 4 seconds; the mean says "a bit slow," the p99 says "one in a hundred users waited four full seconds." The long tail, the slow, worst off slice of the distribution, is disproportionately made of your highest traffic users, users on bad networks, and users deep in long sessions; averaging over it erases exactly the people you should care most about. p50 is a sanity check, not an SLI; p99 is the standard for interactive services; p99.9 is for the most latency sensitive flows (payments, auth), though it gets statistically noisy at low traffic volumes. For correctness: does the response body actually contain the right answer, not just a 200? For freshness: is the data within an agreed staleness bound?

Valid set: everything you're willing to be held accountable for, with explicit, justified exclusions, health checks and synthetic monitors (a restarting pod isn't a user experiencing anything), client cancelled requests (a browser navigating away isn't your failure), non user traffic (internal calls, load tests, migration scripts), and known invalid inputs where a 4xx is correct behavior, not a reliability failure. Every exclusion needs a one sentence justification; unjustified exclusions are how you lie to yourself in your own favor.

The six categories, availability (did it respond?), latency (was it fast?), correctness (was it right?), freshness (how stale?), throughput (could it handle the volume?), durability (is the data still retrievable?), are a menu, not a checklist; most services need two or three, matched to the failure modes users actually complain about.

Vantage point changes the truth you see. Load balancer/edge measurement is easy but blind to DNS, client network, and rendering time. Server side instrumentation gives control and correctness/freshness signal but is blind to everything outside the process. Real user monitoring (RUM), telemetry from the actual browser or app, captures the true end to end experience including network and render time, at the cost of noise from device diversity and the need for sampling. Pick one vantage point per SLI, document it, and don't blend measurements from different vantage points into one ratio, you'll lose track of what you're actually measuring.

Prove it: Write a complete SLI spec for one user journey, event definition, good criteria with concrete thresholds, valid set with explicit exclusions, percentile choice if latency, and measurement vantage point, precise enough someone else could compute it from your logs.

Level 4, Choosing a Target and Sizing the Window.

Capability: Set a defensible SLO target and window, and translate it into concrete allowed failure.

Concepts in this level's cluster: measured baseline over aspiration, tightening over time, window length tradeoffs, rolling vs. calendar windows and their incentives, and translating a target into allowed failure.

Teaching

The wrong move is picking a round, impressive sounding number, "let's say four nines", with no relationship to what your system actually does. The right move: instrument the SLI, watch it for weeks, find your measured baseline, specifically the sustained floor, your reliable bad week, not your best day, and set the target at or just below that floor. This gives you a target you're already meeting (so the budget is real, not perpetually blown from day one) and a target you can tighten over time as you earn real improvement, which is healthier than promising a number you can't hit and staying underwater indefinitely. A target is a commitment you can keep this quarter, not a billboard about ambition.

The window is a dial with two settings. Length: a short window (days) reacts fast and forgives fast, one bad afternoon dominates it, then vanishes; a long window (28, 30 days, often matched to a billing cycle) is stable and resistant to noise, but a bad day lingers in the math for the full month, and confirming a fix worked feels sluggish. 28 days is a common default because it's noise resistant without hiding month scale trends. Shape: a rolling window ("always the last 28 days") slides forward continuously with no reset, a bad day's badness lingers for its full length no matter when it happened. A calendar window (resets on the 1st) is easy to report to the business but creates a real perverse incentive: near month end, with budget already low and only days left before the reset wipes the slate, teams are tempted to push risky changes late in the cycle, betting the calendar will bail them out if it goes wrong. Rolling windows eliminate that "coast to the reset" incentive; calendar windows tend to survive only in contractual SLAs where legal/billing alignment matters.

Once you have a target and window, translate the percentage into concrete allowed failure, this arithmetic is simple but essential, because raw percentages are easy to misread. For a 28 day window: 40,320 total minutes; a 99.9% SLO permits 0.1% no 40,320 ≈ 40 minutes of badness for the whole month. For an event based SLI: (1 − target) no total events in the window. Then run the two direction sanity check: can the business survive that much allowed failure (if not, tighten), and can the team actually sustain that level given its measured history (if not, either loosen the target or invest in reliability work first, scheduled explicitly, before adopting the tighter number)? If the service has an SLA, the SLO must sit above it with a buffer sized to your actual incident response time, enough room to detect, respond, and confirm recovery before a promise to a customer is broken.

Prove it: Choose an SLO target and window for your Level 3 SLI. State the measured baseline you're anchoring to, the window length and rolling/calendar choice with its incentive consequence, and translate the target into the concrete allowed failure amount over that window, then say in one sentence whether it's survivable.

Level 5, The Error Budget: Unreliability You're Allowed to Spend.

Capability: Compute the error budget and use remaining budget as a permission system for risk.

Concepts in this level's cluster: the SLO to budget subtraction, budget as event count vs. equivalent downtime, budget as the currency that resolves velocity vs reliability, budget remaining as permission to take risk, and what actually counts toward the budget.

Teaching

This is the conceptual hinge of the whole discipline. If your SLO is 99.9%, the remaining 0.1% is not a forbidden zone, it is a budget: the amount of failure you are explicitly allowed to incur before anyone should be alarmed. The conversion is one subtraction: allowed failure rate = 100% − SLO target. Denominate it however makes it feel real: as a bad event count (0.1% of 10 million requests in the window = 10,000 allowed bad requests) or as equivalent downtime (0.1% of a 30 day month's 43,200 minutes ≈ 43 minutes). Both represent the same budget; use whichever unit your audience, engineers watching a dashboard, or executives thinking in outage minutes, grasps faster.

The power of this reframe is what it does to organizational conflict. Before error budgets, reliability and velocity were framed as enemies with no shared unit of measurement: developers wanted to ship, operators wanted stability, and every disagreement was a values argument. The budget converts it into accounting: "we have 21,000 bad events remaining; this risky migration historically costs about 2,000; do we want to spend 10% of our remaining budget on it?" Both sides speak the same language, and the number, not seniority or volume, settles the question.

Budget remaining is permission to take risk. With a full or near full budget, you should be shipping aggressively, running the risky migration, doing the chaos experiment, that's exactly what the budget is for. As budget drops to the middle range, normal caution applies and you start watching burn rate (Level 8). At low budget, the signal reverses: freeze changes to the code paths your SLI measures, prioritize reliability work, stop shipping features into a service with little runway left. None of these thresholds are universal, they're starting points a team tunes to how its budget actually depletes, and Level 6 turns them into an enforceable policy.

A crucial mindset shift: a fast, ten minute burn is not categorically worse than a slow two week leak, both cost the same currency. A bad deploy that burns a week's budget in ten minutes is fine if you had the budget; a long tail of small degradations can quietly drain the same amount over two weeks with no single alarming moment, which is part of why watching burn rate, not just remaining balance, matters. Stop asking "did something break?" (of course things break) and start asking only: how much did that cost, and how much is left?

What counts toward the budget is exactly and only what your SLI spec's "bad events" definition says counts, this ties the budget inseparably back to the precision work of Level 3. If planned maintenance is excluded from valid events in the SLI, it doesn't burn budget either; sloppy counting here erodes trust in the number as a governance tool.

Prove it: Compute the error budget for your SLO two ways, bad event count and equivalent downtime, using a realistic traffic volume, then write a paragraph naming one risky action you'd happily take with a full budget and refuse with an empty one.

Level 6, Error Budget Policy: Making the Budget Have Teeth.

Capability: Write a pre agreed, tiered, owned policy that turns the budget number into governance.

Concepts in this level's cluster: why pre agreement (not mid crisis negotiation) is the only kind that works, the three tiers (healthy/low/exhausted) and what changes at each, how tiers dissolve the dev vs ops conflict, calibrating thresholds to historical data, the escape hatch, the named owner, and exit criteria.

Teaching

A budget everyone admires but no one acts on is theater. What gives it force is an error budget policy, a short document, agreed by both engineering and product/business in advance, specifying exactly what happens as the budget depletes. "In advance" is non negotiable, because humans are terrible at negotiating rules mid crisis: loss aversion, sunk cost, and social pressure all conspire to override cooler judgment when a launch is on the line and the budget is thin. A policy negotiated when the budget was full and nobody had skin in the game reflects everyone's actual values; a policy invented at 11pm before a launch reflects whoever had more political capital that night.

A workable policy uses three named tiers. Healthy (a meaningful majority of budget remaining): normal velocity, features ship, risky deploys get standard review, an explicit green light, not just the absence of red. Low (budget meaningfully consumed but SLO not yet breached): not a freeze but friction, risky changes get mandatory extra review and a verified rollback plan, reliability work gets bumped into the sprint, and stakeholders get notified of status. Exhausted (SLO breached or imminent): a feature freeze, no new features or risky changes ship, all engineering effort redirects to reliability until the budget recovers to the low threshold. This is the tier most likely to draw pushback, which is exactly why pre sign off matters: the engineer isn't blocking a launch out of stubbornness, they're both following a rule both sides already agreed to.

This mechanism is precisely what dissolves the classic dev versus ops conflict, "should we ship this?" becomes "what does the pre agreed policy say at this budget level?", replacing a values dispute with a shared, neutral number. It only works if both sides actually signed; an engineering only policy is a wish, not a governance instrument.

Thresholds must be anchored to measurement, not round numbers pulled from intuition, pull twelve months of historical budget consumption, find levels that stayed quiet during genuinely healthy periods and would have triggered during genuinely bad ones, and write the exact threshold precisely enough that two people reading it couldn't disagree about whether it's been crossed.

Two refinements make the policy real rather than a roadblock. An escape hatch: a narrow, explicit exception, typically active security vulnerabilities and in progress outage mitigations, that ships regardless of tier, with a notification requirement (e.g., owner informed within an hour) so it isn't abused as a loophole for "this feature is really important." And a named policy owner, a role, not a person, with the organizational standing to actually call and hold a freeze, plus a backup for when they're unreachable, because a policy nobody enforces is theater again. Finally, exit criteria: the freeze lifts when budget recovers to the low threshold and the owner makes an explicit declaration that root causes have been addressed, budget recovery alone doesn't auto lift it, because an automatic exit undermines the sense that governance is actually happening.

Prove it: Draft a one page policy with three tiers and their specific thresholds/actions, a named enforcing owner, an emergency escape hatch, and the one sentence you'd use to get a skeptical product lead to pre sign it.

Level 7, Alerting on Symptoms, Not Causes.

Capability: Page humans only for user facing pain; use internal causes for diagnosis, not for waking people up.

Concepts in this level's cluster: symptom based vs. cause based alerts, the four properties every page must pass (urgent, actionable, requires judgment, reflects real impact), alert fatigue as an active destroyer of response quality, and the audit workflow (inventory becomes classify becomes score becomes keep/demote/delete becomes consolidate becomes verify thresholds).

Teaching

A symptom based alert fires because the user is hurting right now, the SLI is violated, requests are failing, latency has crossed a threshold users feel. A cause based alert fires because some internal machine level condition crossed a threshold, CPU at 85%, a queue backing up, a disk filling. Both are real signals, but they answer different questions: "is the user hurting?" versus "is something inside running hot?" The discipline that prevents most operational misery: page on symptoms, diagnose with causes. High CPU that isn't affecting the SLI is not a reason to wake anyone at 3am; it becomes interesting only as a clue after a symptom alert says users are already hurting. Wiring every internal thermal probe straight to the siren (to borrow the lesson's smoke alarm image) means the siren screams for the fridge compressor cycling every night, and after a week of that, nobody gets out of bed for the real fire either.

Every alert that pages a human should pass four tests. Urgent, needs action now, not next sprint; urgency is about time to harm, not time to notice. Actionable, there's a concrete step a human takes right now (not "investigate further" in the abstract); if the honest answer to "what does the responder do?" is "look at it and see," it's a notification, not a page. Requires human judgment, if the correct response is always the same safe, mechanical sequence, automate it instead of waking a person; the reason to interrupt a human is genuine novelty or ambiguity. Reflects real user impact, the connection to user harm must be direct and present, not theoretical and three failure steps removed. Anything failing one of these four is not a page; it's a ticket, a dashboard panel, or a deletion.

Alert fatigue is not merely an annoyance, it actively destroys the detection mechanism itself. After weeks of noisy, non actionable pages, responders develop, correctly from their statistics, a prior that "pages are probably noise," and they respond to genuine incidents with the same half asleep dismissal as the forty seventh CPU spike. This is why cause based signals shouldn't disappear, they remain essential for diagnosis, feeding dashboards (where an engineer, already alerted by a symptom page, drills into cause), tickets (a cause metric trending toward eventual user harm, disk filling over two weeks, deserves a human fixing it during business hours, not a 3am page), or automated remediation (a cause condition with a safe, known good mechanical response should be handled by a bot, with the human reviewing the log the next morning).

The audit workflow: inventory every alert (name, expression, threshold, current routing); classify each as symptom or cause (can you describe the condition in SLI terms? then it's probably symptom; does it require internal implementation knowledge to interpret? probably cause); score pager routed alerts against the four properties; assign a decision, keep (pager, symptom based, passes all four), demote (dashboard/ticket/chat, cause based or failing a property), or delete (no diagnostic value, redundant, or reliably harmless); consolidate duplicate alerts that would co fire for the same incident, keeping the single highest level symptom alert and demoting the derivative ones; and finally verify that kept thresholds trace back to the SLO/error budget math, not to a number someone typed years ago.

Prove it: Classify at least six real or realistic alerts as symptom or cause; for each, decide keep/demote/delete and justify against the four properties; name the single symptom based page you'd keep if allowed only one.

Level 8, Burn Rate Alerting on the Error Budget.

Capability: Alert on the speed of budget consumption, using multiple windows in parallel to catch both spikes and slow leaks.

Concepts in this level's cluster: burn rate as a present tense multiplier, why fixed thresholds fail (ignore duration, ignore the SLO target, fire on blips, miss slow leaks), fast burn vs. slow burn alerts, multi window confirmation to cut false alarms, and the three way tradeoff (detection time / budget consumed before notification / false alarm rate).

Teaching

A fixed threshold ("page if error rate exceeds 2%") is a blunt instrument: it fires identically whether the badness has lasted thirty seconds (probably noise) or six hours (a genuine slow drain), and it's indifferent to what your actual SLO target implies is dangerous. The better tool is burn rate: how fast you're spending the error budget right now, relative to the pace that would exhaust it exactly at the end of the window. Burn rate 1 no means sustainable, spend at this rate for the rest of the window and you land at exactly zero remaining, by design. Burn rate 10 no means you'll be broke in a tenth of the window; burn rate 60 no means hours, not days. Crucially, burn rate is a present tense multiplier, not a prediction, it says "if this continues exactly as it is right now, here's when you hit zero," not "this will definitely get worse."

Fixed thresholds fail in four specific ways burn rate fixes: they ignore duration (folding severity and time into one number), ignore the SLO target (3% error rate is fine against a 99% SLO, catastrophic against 99.99%), fire on transient blips that self heal and train responders into alert fatigue, and miss slow leaks that sit just above target for weeks and quietly exhaust the whole month's budget while looking harmless minute to minute.

The mature pattern is multi window, multi burn rate alerting, running more than one alert rule in parallel because different failure shapes need different lenses. A fast burn alert uses a short window (minutes to an hour) and a high burn rate threshold, designed to catch acute, high severity incidents, a bad deploy, a dependency going dark, and page immediately; the short window gives speed, the high threshold filters out a ninety second retry storm blip. A slow burn alert uses a long window (hours) and a lower, sustained threshold, designed to catch chronic, moderate degradation, a subtle regression, a slowly worsening dependency, that never trips the fast burn's high bar but would still exhaust the whole budget over days; this typically routes to a ticket, not a page, since it's urgent but not 3am urgent. The two are complementary, not redundant, each covers a failure shape the other structurally cannot see.

A refinement, multi window confirmation, requires both a short window and a slightly longer window to simultaneously exceed the fast burn threshold before paging, this trades a small amount of detection speed for a meaningful cut in false alarms, because a genuine ongoing incident shows up in both windows while a self resolving thirty second spike gets diluted out of the longer one.

Every alerting configuration lives inside an unavoidable three way tradeoff: detection time (how fast you learn), budget consumed before notification (how much damage accrues before a human is paged), and false alarm rate (how often you're woken for nothing). Tightening any one worsens at least one of the others, shorter windows detect faster but get noisier; higher thresholds cut noise but miss slow leaks; earlier firing on less evidence lowers budget consumed before page but raises false alarms. There is no configuration that optimizes all three; the discipline is writing the tradeoff down explicitly ("we accept 5% of monthly budget consumed before page for this level of detection speed, given our traffic and on call response time") rather than leaving it implicit. Thresholds and windows should be derived from your SLO window, traffic volume, deploy cadence, and incident response capability, not copied wholesale from a book's worked example.

Prove it: Design a scheme with at least two alerts, for each, the burn rate multiplier, window length(s), page vs ticket routing, and the real world failure it's meant to catch, plus a paragraph naming the detection time / budget consumed / false alarm tradeoff your choices make.

Level 9, On Call, Runbooks, and Dashboards That Answer Questions.

Capability: Build the human and operational layer so a page leads to calm, fast resolution instead of a panicked archaeology dig.

Concepts in this level's cluster: humane on call design (coverage, follow the sun, compensation, the per shift page cap treated as a reliability bug), the five part runbook (meaning, confirm impact, diagnostics, mitigations, escalation), top down dashboards vs. bottom up walls of metrics, and blameless postmortems that feed the system.

Teaching

A perfect alert that pages the right person about real user pain is still useless if that person, jolted awake, has no idea what it means or where to start. On call must be humane or it self destructs: a sustainable rotation with a real primary and secondary and a written, tested escalation chain (not "escalate to your manager" as a vague gesture, but a named person with a named number); follow the sun handoffs across time zones where feasible, with a disciplined written handoff of what happened and what's still open; real compensation for the burden of carrying a pager; and, the concept most teams learn only after something breaks badly, a hard per shift page cap (a reasonable starting point is three to five actionable pages per twelve hour overnight shift) that you treat as a reliability bug when exceeded, not evidence the engineer needs to be tougher. Ten pages a night means Levels 7, 8's alert discipline is broken; the fix is fewer, better alerts, never a tougher human.

Two artifacts make a page survivable. A runbook is the document opened the moment the alert fires, not comprehensive documentation, but decisive, answering five specific questions: (1) what does this alert mean, in one plain English paragraph, not a query string; (2) how do I confirm real impact before touching anything, naming two or three specific signals; (3) what are the first three to five diagnostic steps, specific and numbered, not "investigate logs"; (4) what are the known mitigations, ordered least to most invasive, each stating what it does, how to execute it, and how to verify it worked (rollback, failover, feature flag disable are the common shapes); (5) when and how to escalate, with a named person, a named channel, and a time based trigger so the engineer doesn't have to make a judgment call about whether they're "allowed" to ask for help. A page without a runbook is a half finished alert, you decided to wake someone and told them nothing.

A dashboard that answers questions is built backward from the questions an engineer needs answered during an incident, not forward from every metric the system happens to emit. The top down structure has three layers: the first row answers "are users in trouble right now?" (SLIs for key journeys, budget remaining, current burn rate, green means most pages can stop right here); the second layer answers "where is the trouble?" (broken down by region, dependency, or endpoint, narrowing the search); the third layer answers "what is likely causing it?" (the leading cause based indicators, database latency, queue depth, recent deploys, that belong here, one layer down, never at the top). A bottom up dashboard that opens with infrastructure metrics trains responders to reason about causes before they've even confirmed a symptom exists, wasting time fixing things that were never the problem.

The blameless postmortem wraps it all: a structured review that assumes engineers made reasonable decisions given the information and tools available, asking not "who missed this?" but "what about our system made this signal hard to catch?" This isn't moral relativism, it's a recognition that punishing the human who happened to be on call does nothing to close the actual observability or runbook gap, and actively teaches the next on call engineer to hide uncertainty rather than escalate honestly. A useful postmortem has a factual timeline (written within 48 hours, from logs and timestamps, not memory), a quantified impact section tied back to SLO/budget terms, root cause and contributing factors analysis, a "what went well" section, and, the part that actually matters, action items: specific, owned by a named person, tracked to completion, feeding directly back into SLIs, SLOs, runbooks, alerts, and dashboards so the system is measurably smarter after every failure.

Prove it: For one alert from Level 8, produce (1) an on call expectation note (rotation shape, escalation, per shift page cap), (2) a runbook (meaning, confirm impact, diagnostics, mitigations, escalation trigger), and (3) a sketch of the top down dashboard a responder would open.

Level 10, Composing a Reliability Program That Funds Itself.

Capability: Assemble every level into one coherent program, scoped correctly, and defend it in the language of cost and trade off.

Concepts in this level's cluster: the coherence chain (each piece load bearing for the next), service scoping criteria, differentiated rigor for user facing vs. internal dependencies, the four question VP defense, and the distinction between having SLOs and running a program.

Teaching

The final level isn't a new technique, it's the judgment to assemble everything below into a program where the pieces reinforce each other instead of standing alone. The recurring failure mode is locally sensible, globally incoherent: a beautifully precise SLI with no target set for it; an SLO with no one watching the resulting budget; a budget with no policy, so blowing it changes nothing; gorgeous burn rate alerts pointing at no runbook, paging an on call rotation already numb from cause based noise. The fix is to treat each piece as explicitly load bearing for the next: the SLI measures what users feel becomes the SLO target comes from measured baseline becomes the error budget is computed directly from the SLO becomes the policy gives the budget pre agreed teeth becomes burn rate alerts watch it drain, fast and slow becomes the alerts point at runbooks becomes runbooks and alerts feed postmortems becomes postmortems update the SLI, SLO, runbooks, and policy, closing the loop. Break any single link and everything downstream becomes decorative.

Master move one is scope: deciding which services even enter the full program, and being explicit about it. A service earns the full treatment if a real user directly feels its failure, if it's a critical dependency of something users feel (an auth service or pricing engine no user ever sees by name but that every user facing request depends on), or if there's a contractual SLA consequence attached to it. An internal batch job that simply reruns cleanly tomorrow does not need a pager, a burn rate scheme, or a tiered policy, forcing SLOs onto everything dilutes attention and breeds exactly the alert fatigue the discipline exists to prevent. Rigor should scale with blast radius: a user facing checkout path gets RUM based SLIs, p99/p99.9 latency, a tight policy with a real freeze trigger, both fast and slow burn alerting, and a tested runbook; an internal auth dependency might get a synthetic probe availability SLI, p95 latency, a single tier policy, and only a fast burn alert (a slow burn there is a product conversation, not an incident); a non time sensitive internal pipeline might get a completeness check and a ticket level alert with no pager and no formal runbook at all.

Master move two is defense: being able to sit across from a skeptical VP and answer, in their language, four questions, what reliability are we buying (the SLO, translated into plain English minutes of badness per month); what are we deliberately not buying (why not one more nine, and what would it cost); how does the error budget convert that decision into daily engineering behavior (what changes at each tier, and who decides); and what does an actual budget exhaustion event look like. If the VP can't answer these, the policy can't be enforced, when the budget drains and engineering says "we need to freeze," an executive who never bought into the framework will simply override it, once, then again, until the policy is understood as advisory and the whole program rots. The single most effective reframe: reliability is a product feature with a price and a budget, not an absolute or a moral virtue. "We owe users 100% reliability" sets you up to fail and feel bad about it forever; "we deliver 99.9%, it costs X in engineering time and Y in infrastructure, and we've chosen not to spend Z more for a marginal nine users can't perceive at our current scale" is a defensible, revisable business decision that the budget then enforces day to day.

The difference between having SLOs and running a program is the difference between a gym membership and a training regimen: a program has a named owner, a cadence (monthly SLO reviews, quarterly scope reviews, postmortems triggered by real budget draws, annual policy reviews), a feedback loop where postmortem learnings actually change the SLI/SLO/runbooks/policy, and genuine business integration where budget status is a first class input to sprint prioritization, not an afterthought on a dashboard nobody opens.

Prove it: Produce an end to end reliability program dossier for a product: which services are in scope and which deliberately aren't (with reasoning); for each in scope service, its SLI spec, SLO target/window, computed error budget, and a policy tier; the burn rate alert scheme and on call/runbook/dashboard layer that backs it; and a 3, 4 paragraph plain English VP defense, what reliability the business is buying, what it's deliberately not buying, and how the budget turns that into daily engineering behavior.

Glossary.
Actionable alert: An alert telling the responder exactly what decision to make right now; "wait and see" is not actionable.
Alert audit: A periodic review of every alert asking whether each is still urgent, actionable, and distinct, pruning duplicates and noise before they erode trust.
Alert fatigue: The state where excessive low signal pages train engineers to ignore or reflexively dismiss the pager, the single biggest enemy of responsive on call.
Allowed failure: The complement of the SLO target, the fraction of events permitted to be bad before the objective is violated.
Availability SLI: An SLI measuring the fraction of requests that received a successful (non error) response.
Blameless postmortem: An incident review focused on what happened and why the system allowed it, not on assigning personal fault.
Budget consumption: The fraction of the error budget spent so far in the current window.
Budget remaining: The inverse of consumption, allowed failure not yet spent; high remaining signals permission to take risk, low signals time to stabilize.
Budget tier (healthy / low / exhausted): The three bands of an error budget policy, each triggering different engineering and product behavior.
Burn rate: The speed of error budget consumption relative to the rate that would exactly exhaust it by window's end; 1 no is sustainable, 10 no exhausts it in a tenth of the window.
Burn rate multiplier: The numeric factor defining "fast" vs. "slow" burn thresholds.
Calendar window: A measurement window resetting on a fixed calendar boundary; easy to report, but creates a coast to the reset incentive near the boundary.
Cause based alert: An alert firing on an internal machine condition (CPU, queue depth); useful for diagnosis, wrong as a primary page trigger.
Correctness SLI: An SLI measuring whether responses are semantically right, not merely status code successful.
Dashboard that answers questions: A dashboard designed around the specific questions asked during an incident, not a flat wall of every available metric.
Detection time: Elapsed time between degradation onset and alert firing.
Dev versus ops conflict: The structural tension between shipping speed and stability incentives, resolved by making reliability a shared quantified constraint.
Durability SLI: An SLI measuring the probability that written data can still be read back correctly later.
Error budget: The total quantity of allowed failure derived from the SLO over the window, a countable resource, not a forbidden zone.
Error budget policy: The written, pre approved document specifying mandatory actions at each budget tier.
Escalation path: The pre agreed sequence of contacts notified if the primary responder can't resolve an incident in time.
Escape hatch: A policy clause allowing narrow, defined risky actions (security fixes, active outage mitigations) even during a freeze.
False alarm rate: The proportion of pages that fire with no real user facing problem; the primary driver of alert fatigue.
Failover: Shifting traffic from a failing component to a healthy replica, a mitigation, not a root cause fix.
Fast burn alert: A short window, high threshold burn rate alert catching acute, high severity incidents; typically pages immediately.
Feature freeze: The state, triggered by an exhausted budget, where no new features or risky changes ship until reliability recovers.
Fixed threshold alert: An alert firing on an absolute metric value regardless of duration or SLO context; blunter than burn rate alerting.
Follow the sun: An on call model rotating responsibility across time zones so engineers are only on call during local waking hours.
Freshness SLI: An SLI measuring how recently served data was updated.
Good events: The subset of valid events meeting the success criteria, the SLI's numerator.
Health check exclusion: Removing synthetic/internal probe traffic from SLI calculations so it doesn't artificially inflate the number.
Latency SLI: An SLI measuring response time distribution, typically expressed at a percentile.
Long tail: The slow/failed portion of a distribution invisible in averages but disproportionately impactful.
Mean vs. percentile: The mean hides outlier magnitude; percentiles directly expose the slowest N% of requests.
Measured baseline: Historical SLI performance used to anchor a defensible SLO target.
Measurement vantage point: Where SLI data is collected (RUM, load balancer, server, synthetic probe), different points see different failure modes.
Measurement window: The time span over which SLI data is aggregated for a compliance verdict.
Mitigation: Any action reducing user impact during an incident without necessarily fixing root cause.
Multi window multi burn rate alerting: Evaluating burn rate over at least two windows simultaneously to catch both spikes and slow leaks while suppressing noise.
Number of nines: Shorthand for availability targets (99.9% = three nines); each additional nine roughly divides allowed downtime by ten and raises cost sharply.
On call rotation: The schedule determining who responds to pages, designed for sustainable, fairly distributed burden.
Page: A high urgency, immediate response alert reserved for present, real user impact requiring human judgment.
Per shift page cap: A limit on pages per shift; exceeding it signals an alerting problem, not a tougher engineer problem.
Percentile (p99, p99.9): The value below which a given percentage of observations fall; higher percentiles characterize worst case experience.
Policy owner: The named role accountable for enforcing, updating, and declaring the lift of an error budget policy.
Real user monitoring (RUM): Performance/error telemetry from actual user clients, capturing the full end to end experience.
Reliability: The continuous ratio of good events to total events for a system, scoped to a specific population and interaction, never a binary.
Reliability as a product feature: Framing reliability as a costed, deliberate product decision, not an absolute virtue.
Reliability program: The full organizational system connecting scoping, SLIs, SLOs, budgets, policy, alerting, on call, and postmortems into one coherent, owned practice.
Rollback: Reverting to a previously known good deployment; usually the fastest mitigation for a regression caused by a code change.
Rolling window: A continuously advancing measurement window with no calendar reset.
Runbook: A document tied to a specific alert telling the responder what it means, how to confirm impact, first diagnostics, mitigations, and when to escalate.
Service Level Agreement (SLA): An external contract with consequences, set looser than the internal SLO to provide headroom.
Service Level Indicator (SLI): The precise, measured ratio of good events to valid events, a fact, not a target.
Service Level Objective (SLO): The internal, chosen reliability target for an SLI over a window, a commitment, not a contract.
Service scoping (SLO eligibility): Deciding which services deserve the full SLO/budget/alerting machinery.
Slow burn alert: A long window, moderate threshold burn rate alert catching sustained, quiet degradation.
SLO target: The numeric threshold defining SLO success; a deliberate choice informed by baseline and user expectations, not a technical ceiling.
Symptom based alert: An alert firing on user facing degradation, the correct trigger for pages regardless of internal cause.
Throughput SLI: An SLI measuring whether a service successfully processed the required rate/volume of work.
Ticket vs. page: The routing decision between queued work (ticket) and immediate interrupt (page).
Top down dashboard: A dashboard organized from user facing health down through causes, so a responder drills only as deep as necessary.
Uptime: A coarse, colloquial reachability measure that misses partial degradation, latency, and correctness failures.
User facing vs. internal dependency: The distinction driving how much SLO rigor a service deserves.
Valid events: The full denominator set for an SLI, with justified inclusions and exclusions.
Velocity vs. reliability tradeoff: The fundamental tension the error budget makes explicit and quantitative, remaining budget funds speed, an exhausted budget demands caution.


Part 5. Reliability Is A Number.

L01, Reliability Is a Number, Not a Vibe.
The up/down binary is a lie your monitoring dashboard tells you: reliability is a ratio of good interactions to total interactions, and 100% is not just unachievable, it's the wrong goal.

Tier: Beginner Lesson handle: A half page note that reframes one service's reliability as a ratio and argues why 100% is the wrong target for it.

Intuition.

Picture a busy urban hospital on a Tuesday afternoon. Is the hospital "up" or "down"?

The question is obviously too blunt to be useful. The emergency department is running at full capacity. Radiology has a two hour backlog because one machine is being serviced. The pharmacy is dispensing prescriptions without issue. One surgical suite is offline for scheduled maintenance. The cafeteria closed early because of a staff shortage. Two patients in the waiting room have been waiting longer than they should because the triage nurse called in sick.

If you asked someone in the waiting room "is the hospital working?", they might say "sort of, I've been here forty minutes and nobody has called my name." If you asked the charge nurse, she'd say "yes, we're fully operational", because in her mental model, a hospital is operational as long as the emergency department can accept patients. If you asked the CEO looking at aggregate discharge numbers, she'd say "yes, it was a strong afternoon." Three people, three different readings of the same reality.

Your software service works exactly like this hospital. At any given moment, most requests are succeeding, some are failing, some are slow enough that users abandon them, and a small fraction hit a bad shard or a degraded region and get errors that nobody else sees. The service is not "up" or "down." It is operating at some level of quality, and that quality is different for different users in different situations right now.

The binary, the red/green dot, the status page that says "All Systems Operational", is a compression of that messy analog reality into something comforting that loses almost all the information. It tells you the homepage loaded from a server in the same datacenter where your monitoring agent lives. It tells you almost nothing about the user in a different region hitting a slow database replica, or the mobile user whose request timed out at the CDN edge, or the batch job that failed silently at 3 a.m. because a downstream API returned a 200 with a malformed body.

The moment you accept that a service is always partially working, that reliability exists on a continuous spectrum rather than a binary switch, everything about how you think about your system changes. You stop asking "is it up?" and start asking "what fraction of people are getting what they came for?" That fraction is a number. Numbers can be tracked, trended, targeted, and improved deliberately. Vibes cannot.

What's actually happening.

The fundamental ratio.

Reliability, at its core, is a fraction:

This is it. Everything else in this guide is an elaboration of this one idea.

Concretely, computing that ratio from raw logs is just a filtered count over a count:

"Events" can be whatever unit of work your service performs: HTTP requests, page loads, checkout attempts, background job runs, database queries, file uploads, WebSocket messages. The unit does not matter as long as it represents one discrete attempt by a user or system to get something done.

"Good" means the event satisfied whatever the user actually needed. A response that returned HTTP 200 but contained an empty body where data was expected is not a good event. A response that returned in 30 seconds when your page needs to be interactive in under 3 is not a good event even if the status code was fine. Goodness is defined by the user's experience, not by your server's internal bookkeeping.

"Total" means every attempt, successes and failures alike. You do not get to exclude the failures from the denominator to make the ratio look better. (There are legitimate exclusions, such as requests that are obviously invalid and that no reasonable SLI should count, more on that in Rung 3, but those are careful surgical exclusions, not a license to hide bad numbers.)

This ratio produces a number between 0 and 1, usually expressed as a percentage. 99.5% means 5 out of every 1,000 events failed to meet the definition of "good."

Why "is it up?" misses so much.

When a developer checks whether their service is "up," they typically do one of a few things: they curl the homepage, they look at CPU and memory in their monitoring tool, or they check whether the main process is running. These are all answers to a question that is subtly different from "are users getting what they need?"

The homepage ping from your laptop or your monitoring agent is almost certainly hitting a fast path: your local network, a CDN cache, or the primary region of your service where the agent happens to live. It does not touch the slow replica in a secondary region that your Australian users are hitting. It does not exercise the checkout flow, only the marketing page. It does not reflect what happens under load at 6 p.m. on a Friday when traffic is three times the midday average.

CPU and memory tell you whether the infrastructure is under strain. They do not tell you whether requests are succeeding. A service can be CPU pegged and still returning correct responses. A service can have normal CPU and be returning garbled data because of a bug in a recent deploy.

Process is running tells you the minimum: that the process hasn't crashed. It says nothing about whether the process is accepting connections, correctly parsing requests, or producing sensible outputs.

None of these is worthless. They are all useful diagnostic signals. But none of them is a measure of reliability as the user experiences it. Reliability measurement needs a vantage point that is close to the user and a definition of "good" that matches the user's expectation. Both of those requirements are absent from the typical "is it up?" check.

An analog reality under a binary label.

Here is a thing that is almost always true of a running service: it is simultaneously working perfectly for most users, working slowly for some, and failing outright for a few. Not because the service is badly engineered, this is the normal operating condition of any system at scale.

Why? Because:
Different users hit different infrastructure. A user whose request lands on a healthy replica gets a fast response. A user whose request is routed to a replica that is a few seconds behind on replication might get stale data or a timeout. Same service, different experience.
Different users have different network conditions. A user on a wired connection in the same city as your datacenter gets a very different latency budget than a user on a lossy mobile connection in a distant region.
Different users exercise different code paths. The fast path that 90% of requests take is well tested and well optimized. The slow path that handles edge cases, account recovery, very old records, large exports, is touched rarely enough that inefficiencies go unnoticed until someone actually hits them.
Failures are rarely total. A bad deploy rarely takes down 100% of traffic. More commonly it degrades 5%, the requests that hit the newly deployed pods. A degraded database takes down the queries that hit a specific shard. A CDN issue affects one PoP. The overall service continues to serve most users while a slice of users suffer.

The binary label, "up", averages over all of this and calls it a 1. The ratio captures it honestly.

Number of nines: what those percentages mean in practice.

When engineers talk about reliability targets, they use "the number of nines" as shorthand. 99.9% availability is "three nines." 99.99% is "four nines." 99.999% is "five nines."

The practical meaning of each target is visible in the arithmetic of how much time or how many requests at that level are failures. You can work this out yourself: if you have 99.9% reliability over a 30 day month and you serve one million requests in that month, 99.9% means one thousand of those requests failed. That is not a negligible number.

A rough intuition: moving from three nines to four nines means reducing your failure rate by a factor of ten. That is a meaningful engineering lift. Moving from four nines to five nines means doing it again. And again for six nines.

What actually matters is not where on the nines scale you sit but whether the target matches what users need and what the business requires. A service that sends weekly newsletters does not need five nines, users would not notice a few minutes of downtime during the weekly send. A service that processes financial transactions during market hours has a very different calculus. The target is set by the use case, not by ambition.

Why 100% is the wrong target.

The idea that your service should be available 100% of the time is intuitive, of course you want everything to always work, but it is wrong in several important ways.

Cost grows faster than benefit. Adding each additional nine of reliability requires progressively more engineering effort, redundancy, and operational overhead. Going from 99% to 99.9% is hard. Going from 99.9% to 99.99% is harder. Going from 99.99% to 99.999% is harder still, and at that point you are engineering against failure modes that are genuinely rare and exotic. The cost curve is steep. The benefit curve, how much users actually notice, flattens out well before you reach the top of the cost curve.

Users cannot perceive the last nines. Human perception has limits. A user does not notice whether a service failed 0.001% of the time versus 0.0001% of the time over the course of a month. The perceived difference rounds to zero. You are spending real engineering resources to buy a reliability improvement that lives entirely below the threshold of human perception.

Their environment adds more noise than you can subtract. Your users' devices crash. Their wifi drops. Their ISP has brief outages. Their browsers have bugs. Their mobile apps have stale caches. The end to end reliability of the experience the user has is bounded not just by your service but by the entire chain of infrastructure between your servers and their attention. If a user's home router introduces 0.1% packet loss, you cannot get their actual experienced reliability above 99.9% no matter how many nines you engineer into your backend. Chasing the last fractional nine in your backend while the user's environment contributes far more failure than that is a category error.

100% requires eliminating all planned maintenance. A 100% target means you can never take a database down for maintenance, never do a rolling restart, never upgrade a dependency. Real systems need maintenance windows. A target that forbids them is not a target, it is a policy that will be violated the moment it collides with operational reality, at which point you either hide the violation or burn the budget in a way that was preventable.

Opportunity cost is real. Every engineering hour spent chasing the sixth nine is an engineering hour not spent building features users want, fixing bugs users notice, or reducing latency users feel. Reliability above the user perceptible threshold is a hidden tax on product development. The right mental model is not "maximize reliability" but "set reliability to the level users need and then spend everything else on product."

Reliability as a tunable number.

Once you accept that reliability is a ratio and that 100% is the wrong target, the natural next question is: what is the right target?

The honest answer is: it depends, and it should be set deliberately rather than assumed. Setting a target requires knowing roughly what the baseline is, what fraction of events are succeeding right now, and knowing what users actually need. Sometimes those two things are close. Sometimes the baseline is worse than users need and work is required to close the gap. Sometimes the baseline is better than users need, which is a signal that engineering resources are being over invested in reliability at the expense of other things.

The target should be set to what users need and not one expensive nine more. This is a design decision with real tradeoffs, and making it consciously is the first step toward having a reliability practice rather than a reliability vibe.

The workflow (copy this).

Use this sequence whenever you want to reframe a service's reliability as a ratio rather than a binary.

Step 1: Pick one user journey.
Do not try to characterize the entire service at once. Pick a single end to end journey a real user takes, "a logged in user submits a form and sees a confirmation" or "a batch job processes one record and writes it to the output table."

Step 2: Define what "good" means for that journey.
Write it down in plain English first. "The user sees the confirmation page within a reasonable time with no error message." Then tighten it: what is "reasonable time"? What counts as an error? What if the confirmation page loads but the underlying record was not actually saved? Define good in terms of what the user needed to happen, not what your server logged.

Step 3: Express it as a ratio.
Fill in the template:

Step 4: Sanity check the target against perceptibility.
If you are considering a target, ask: would a user notice the difference between that target and one that is ten times worse? If not, the target may be more ambitious than it needs to be.

Step 5: Sanity check the target against cost.
Roughly: each additional nine of reliability costs significantly more than the previous one to achieve and maintain. Is the gap between your current baseline and your proposed target worth closing? Is the gap between your proposed target and 100% worth closing?

Step 6: Write the reframe.
Produce the artifact: a half page note that states the journey, states the ratio, and makes the case in plain language for why 100% is not the right target for this specific service. (Template below.)

Produce the artifact.

The artifact for this lesson is a half page note. It is short by design, the discipline of keeping it short forces you to be precise about what matters.

A well filled version of this template is the output you are going for. It should take about fifteen minutes to fill in for a service you know. The value is not the document itself but the thinking it forces: you will probably discover either that you don't have a baseline, that your definition of "good" is fuzzier than you thought, or that the 100% assumption was completely implicit and nobody had ever examined it.

Pitfalls.

Pitfall 1: Homepage ping monitoring
The tell: your monitoring checks that a single endpoint responds with HTTP 200, and you treat that as confirmation the service is healthy.
Fix: confirm that your monitoring exercises at least the critical user journeys, hits the same infrastructure users hit, and checks response quality (not just status code). The homepage ping can stay as one signal among many, it just cannot be the only signal.

Pitfall 2: Confusing "no errors in my testing" with "reliable"
The tell: a developer says "I tested it, it works" and treats that as evidence of reliability. Test environments almost always have faster networks, less contention, smaller data volumes, and less traffic than production.
Fix: measure reliability from production traffic. Testing verifies correctness under controlled conditions. It does not characterize reliability under real load.

Pitfall 3: Treating 100% as the implicit goal
The tell: nobody on the team has ever explicitly chosen a reliability target, but everyone acts as if the goal is to have zero errors and any error is a failure that needs to be fixed immediately.
Fix: make the target explicit. Choose a number. Write it down. Once you have a number, you can distinguish between failures that burn through your allowance and failures that are within acceptable bounds, and you can have a rational conversation about tradeoffs.

Pitfall 4: Measuring availability the infrastructure cares about, not the user
The tell: your reliability metric is "percent of time all servers were responding to health checks" rather than "percent of user requests that succeeded."
Fix: move the measurement vantage point as close to the user as possible. Measure what the user would observe, not what the infrastructure observes about itself.

Pitfall 5: Ignoring the long tail
The tell: your reliability numbers look good because the average or median is fine, but a meaningful slice of users, those hitting edge cases, slow shards, or distant regions, are having a much worse experience.
Fix: look at your reliability distribution across different segments: region, user cohort, endpoint, time of day. Reliability that averages to 99.9% while some users get 95% is not the same as 99.9% for everyone. Percentile based measurement (covered in later rungs) is the right tool here.

Pitfall 6: Conflating the service's reliability with the user's experienced reliability
The tell: your backend shows 99.99% and you treat that as the reliability the user experienced.
Fix: remember that the user's experience is the end to end chain: your service plus the network between you and the CDN, the CDN itself, the last mile connection, the browser, and the device. Your backend number is an input to the user's experience, not equivalent to it. This is one reason why chasing the last nines in your backend has diminishing returns.

Terms used.
Reliability: The fraction of interactions with a system that produce the outcome the user needed. Usually expressed as a percentage of good events over total events.
Uptime: A cruder measure of reliability that asks whether a service was reachable at all during a given period, typically measured by a heartbeat check rather than by real user interactions.
Number of nines: Shorthand for how many nines appear in a reliability percentage. 99.9% is "three nines," 99.99% is "four nines," and so on. Each additional nine represents a ten fold reduction in the failure rate.
Good events: Events, requests, job runs, page loads, that fully satisfied the user's need. The numerator of the reliability ratio.
Valid events: The set of events that should be counted when computing reliability. May exclude events that are trivially invalid (malformed requests, requests from load tests) by design.
Availability SLI: A reliability measurement that asks whether a service responded at all, as opposed to whether it responded correctly or quickly enough.
Measurement vantage point: The location and method from which reliability is measured. A vantage point close to the user (real user monitoring, edge probes) captures more of the user's actual experience than a vantage point inside the datacenter.
Real user monitoring (RUM): A measurement approach that captures telemetry from actual user sessions, in the browser or mobile app, rather than from synthetic probes. Closest possible vantage point to the user.
Long tail: The portion of the distribution of experiences, usually slow or failed requests, that affects a minority of users but is invisible in aggregate averages. Percentile based measurement surfaces the long tail; mean based measurement hides it.
Reliability as a product feature: The framing that reliability, like performance or functionality, is a product characteristic with a cost and a value, to be invested in deliberately rather than maximized by default.
Opportunity cost: The features, improvements, or fixes that could have been built with the engineering effort spent instead on chasing reliability above what users need.

Going deeper.

Read:
The Google Site Reliability Engineering book (available free online) opens with the cultural case for treating reliability as an engineering discipline with explicit targets. The first few chapters establish the vocabulary this guide builds on.
Any postmortem from a major public incident at a large company (many are published openly) is worth reading as a concrete example of partial failure, the service was not "down" in total, but a meaningful fraction of users had a degraded experience.

Practice:
Pick one service you work on or use regularly. Fill in the artifact template from this lesson. Focus especially on defining "good", you will likely find the definition is less precise than you assumed.
Look at how your current monitoring measures reliability. Identify one place where the measurement is a health check or a status code and ask whether it actually reflects user experience.

Bridge to Rung 2:
The ratio you just defined needs three precise vocabulary words to become a useful engineering tool. Right now you have: a description of the measurement (the thing you're counting), a target you want to hit, and an implicit agreement with your users about what you're committing to. In Rung 2, SLI, SLO, SLA, Three Words That Are Not Synonyms, you will learn that these three things have distinct names, distinct owners, and distinct consequences when violated, and why keeping them separate prevents a whole class of confusion that bedevils teams that conflate them.


Part 6. Sli Slo Sla.

L02, SLI, SLO, SLA: Three Words That Are Not Synonyms.
The vocabulary problem: Every reliability conversation collapses into noise when these three terms are used interchangeably, fix the definitions and the rest of the discipline snaps into place.

Tier: Beginner Lesson handle: All three written for the same dimension of one service, the SLI measurement, the internal SLO target + window, the looser external SLA + consequence.

Intuition.

Picture an apartment in the middle of winter.

On the wall there is a thermometer. It shows 68 °F right now. That reading is a fact, it is whatever the air in that room actually is at this moment. You did not choose it. You cannot negotiate it. It simply reports the physical state of the world. That thermometer reading is your SLI: a Service Level Indicator. It is a measurement, not a decision.

Across the room sits a thermostat. You have it set to 70 °F. That setting is a decision you made. You could have set it to 65 or 72. You weighed your comfort against your electricity bill and landed on 70. If the thermometer reads 68, you know the system is underperforming against your target, but you have not hit a crisis yet; the heat will kick on. That thermostat setting is your SLO: a Service Level Objective. It is a chosen internal target for the indicator, over some window of time.

Now open the lease you signed before moving in. Buried in section 7 it says: "Landlord guarantees the unit will remain above 65 °F during heating season. If the temperature drops below 65 °F for more than four consecutive hours, tenant is entitled to a pro rated rent reduction for each affected day." That clause is your SLA: a Service Level Agreement. It is a contract between two parties, with named consequences if it is violated.

Notice three things about how these three objects relate to each other.

First, they are measuring the same thing, air temperature in the apartment, but they are entirely different kinds of object. The thermometer reading is a fact. The thermostat setting is a personal decision. The lease clause is a legal commitment.

Second, the SLA threshold (65 °F) sits below the SLO target (70 °F). That gap is not an accident. If you set your thermostat to exactly 65, the minimum the lease requires, then any momentary dip in heating performance would simultaneously miss your personal comfort goal and breach a legal contract. You would have no warning, no buffer, no time to call maintenance before owing your tenant a rent credit. The five degree gap between 70 and 65 is headroom. It is the space in which things can go wrong without consequences becoming financial or legal.

Third, notice what happens if the landlord never set a thermostat at all and just hoped the furnace would keep the apartment above 65. When the tenant calls to complain the place is 62 °F, the landlord has no early warning system, they only find out about the problem at the moment the contract has already been breached. That is the trap of an SLA with no SLO behind it.

Hold this apartment picture in your head. Everything in this lesson is just that picture translated into software.

What's actually happening.

The SLI: a fact about your system.

A Service Level Indicator is a ratio (or a measurement) that captures how well your service is behaving right now, or over some recent window. The most important word in that sentence is "measured." An SLI is not what you want, not what you promised, it is what the system is actually doing, as reported by your monitoring infrastructure.

The most common SLI shape is a ratio of good events to valid events:

For availability, a "good event" might be an HTTP request that received a response with a status code below 500. A "valid event" is any HTTP request at all (perhaps excluding health checks and synthetic probes). If you received 9,800 good responses out of 10,000 valid requests in the last hour, your availability SLI for that hour is 98%.

For latency, the SLI might be expressed as a percentile: "the 99th percentile response time of valid requests." If your p99 latency is 320 ms right now, that is your SLI. It is a measurement, not a target.

A few properties that make an SLI a good SLI:

It reflects the user's experience. If users would notice a degradation, the SLI should move. If users would not notice, the SLI probably should not be the primary measurement. A CPU utilization metric by itself is not a great SLI, a user does not directly experience CPU. But if high CPU causes slow responses that users experience, latency or error rate are better SLI choices.

It is measurable and reproducible. Two engineers, given the same raw event data and the same SLI definition, should compute the same number. This means the definition needs to be explicit: what counts as a valid event? What counts as a good event? What vantage point is the measurement taken from? (Your load balancer logs? Your client side instrumentation? A synthetic probe from a third party region?)

It is a single number (or a small set of numbers). The point of an SLI is to compress the health of a service dimension into something humans can reason about. A dashboard with 200 metrics is not an SLI, it is a pile of signals. An SLI is the distillation.

The most common types of SLI are availability (good / total), latency (percentile of response time), correctness (fraction of responses that give the right answer), freshness (how recently data was updated), throughput (rate of successful operations), and durability (fraction of stored data still retrievable). Each type answers a different question a user might ask: "Did it respond? Was it fast? Was it right? Was it current? Could it handle my load? Is my data still there?"

At this rung, you do not need to worry about the craft of writing a precise SLI (that is rung 3). For now, what matters is that the SLI is the measurement layer, a fact, not a decision.

The SLO: a target you chose.

A Service Level Objective is an internal decision about where you want your SLI to land over a defined window of time.

The crucial word is "internal." An SLO is not a promise to a customer. It is a commitment to yourselves, the engineering team, the product team, the business, about the standard you are holding yourselves to. Nobody sues you for missing an SLO. There is no credit to issue. There is no contract clause. The SLO is the thermostat setting on the inside of the apartment.

An SLO has three components: a target, a measurement window, and the SLI it applies to.
Target: the threshold the SLI must meet. "99.5% of requests must receive a good response." "p99 latency must be below 400 ms."
Window: the period over which the measurement is taken. "Over any rolling 30 day period." "In a given calendar month."
SLI: the specific measurement being bounded. You need both the numerator and denominator specified precisely, vagueness here leads to disagreements later.

A complete SLO might read: "Over any rolling 28 day window, at least 99.5% of valid HTTP requests to the checkout API must receive a response with a non 5xx status code within 2 seconds."

Notice that an SLO is always slightly aspirational but must be grounded in reality. If your service actually delivers 97% availability today and you write an SLO of 99.9%, you have not improved your reliability, you have just guaranteed that you will be in constant violation of your own internal target. The right SLO starts by measuring your SLI over several months of history to understand your realistic baseline, and then setting a target that is slightly better than your natural performance, anchored to what the business and users actually need.

Because the SLO is internal, it is also adjustable. If you discover the target is set too tight (you are burning engineering attention on incidents that users do not care about) or too loose (users are noticing degradations that the SLO does not catch), you can revise it. SLOs should be living decisions, not permanent tablets.

One more thing: the window matters more than most people initially appreciate. A monthly calendar window means that all your SLO budget resets on the first of the month. A rolling 30 day window means the budget is always measured against the last 30 days, which is smoother and harder to game. The choice has real behavioral consequences, more on that at rung 4.

The SLA: a contract with consequences.

A Service Level Agreement is a commitment made to an external party, typically a paying customer or class of customers, that carries named consequences if violated.

The consequences are what make an SLA fundamentally different from an SLO. Breaking an SLO might trigger an internal discussion, a postmortem, or a decision to pause feature work. Breaking an SLA might trigger a service credit to a customer's account, a refund, a financial penalty, a breach of contract claim, or the right to terminate a subscription. The stakes are categorically different.

SLAs are almost always negotiated or published by business and legal teams, not purely by engineers. Engineers provide input, "here is what we can reliably deliver given our current architecture", but the final document involves commercial terms, legal language, and commitments that go beyond a technical target. This is why engineers who have never read an SLA sometimes think they are just "a stricter SLO." They are not. They are a different kind of object entirely.

Most SLAs are set on a small number of highly visible dimensions: availability (the one customers most often ask about), sometimes latency for performance sensitive products, sometimes support response time. They are typically expressed in "nines", 99%, 99.5%, 99.9%, 99.95%, and the difference between, say, 99.9% and 99.99% is not just a marketing number. At a monthly scale, 99.9% allows roughly 43 minutes of downtime; 99.99% allows roughly 4 minutes. These differences translate directly into engineering investment.

Not every service has an SLA. Internal services, the authentication microservice that your own payment team calls, the data pipeline that your own analytics team reads from, typically operate under SLIs and SLOs but have no external contract attached. This is entirely correct. SLAs make sense when a paying customer is relying on a commitment and has the leverage to enforce it. Internal teams usually work out reliability expectations informally or through internal SLOs, not legal agreements.

The ordering: measure, aim, promise.

The natural sequence is:
Measure the SLI. Before you can set any target, you need to know what your system is actually doing. Run monitoring for several weeks. Look at the distribution. Understand your baseline.
Aim at the SLO. With measured data in hand, choose a target that is slightly above your natural performance and anchored to what users actually need. Write the window. Communicate it internally. Start tracking error budget.
Promise the SLA below the SLO. Once you have operated against the SLO for a while and have confidence in your ability to hit it, you can make a looser external promise. The SLA target must be below the SLO target, leaving a meaningful buffer.

This ordering matters. Teams that skip step one and jump straight to promising an SLA are writing checks the infrastructure has not proven it can cash. Teams that set an SLO before measuring their baseline often set it wrong and spend months either in perpetual violation or blissfully unaware that their service is quietly degrading.

Measure first, aim second, promise last, each step is grounded in the one before it.

Why SLA must be looser than SLO: the headroom argument.

This point deserves its own explanation because it surprises people when they first encounter it.

Suppose your availability SLO is 99.9% over a rolling 30 day window. That means you are allowed roughly 43 minutes of bad responses per month before you breach the SLO. Now suppose you set your SLA at exactly 99.9% as well.

The problem: the moment you have a bad week, a botched deployment, a database failover that took longer than expected, a dependency outage that was entirely outside your control, you will burn through your error budget, miss your SLO, and simultaneously breach your SLA contract. You have no warning layer. The first signal you get that something has gone wrong financially and legally is the moment you are already in breach.

If instead your SLA is set at 99.5%, you have built in 40 basis points of headroom. You can miss your SLO, badly, on a rough month and still honor your external commitment. That headroom also gives your legal and customer success teams time to act: proactively communicating with affected customers, offering goodwill credits before the formal breach trigger, managing the relationship rather than reacting to a contract violation.

The gap between the SLO and the SLA is not laziness or dishonesty with customers. It is engineering prudence. It acknowledges that real systems have bad weeks, that dependencies fail, that you cannot predict every outage. The headroom is the system absorbing realistic variance while the contract remains intact.

How much headroom? There is no universal rule. A common starting point is to look at the worst month of SLI data you have measured, and set the SLA below that historical worst case, with some additional margin. If your worst recorded month was 99.3% availability, setting an SLA of 99.0% gives you comfortable room. If you have never seen availability drop below 99.8%, a 99.5% SLA might be appropriate.

The trap: an SLA with no SLO behind it.

This is the single most common mistake teams make when they first encounter SLAs.

Marketing or sales commits to an availability SLA in a customer contract, "we guarantee 99.9% uptime", without any internal SLO, monitoring, or error budget machinery behind it. The engineering team has no idea the SLA exists, or knows it exists but has no systematic way to track whether they are on track to meet it.

The result: the first time a customer asks for a credit under the SLA, the engineering team scrambles to reconstruct uptime from logs, realizes they cannot agree on what "uptime" means in the context of the contract, and either disputes the customer's calculation or quietly issues a credit to make the problem go away. The SLA has become a liability with no corresponding internal discipline.

The correct posture is: the SLO is the mechanism that makes the SLA achievable. The SLO's error budget is the early warning system. When the error budget starts running low, the team is alerted before the SLA is at risk. The SLO is the thermostat; the SLA is the lease clause. You need both, in that order.

The workflow (copy this).

This workflow walks you through producing the three line artifact, one SLI, one SLO, one SLA, for a single dimension of a single service. Work through it top to bottom.

Step 1: Name the service and the dimension.

Pick one service (a specific API, a pipeline, an application) and one dimension of reliability that matters to a user of that service. Resist the urge to do all dimensions at once. Focus.

Examples of dimensions: availability of the checkout API, latency of the search endpoint, freshness of the product catalog sync, durability of uploaded files.

Write it down: "Service. Dimension."

Step 2: Write the SLI.

The SLI is a ratio (or a percentile) of good events over valid events. You need to specify:
What counts as a valid event? (All non health check requests? All write operations? All scheduled sync runs?)
What makes an event "good"? (Non 5xx response within 2 seconds? Sync completed within the last 15 minutes? All bytes stored and retrievable?)
What is the measurement vantage point? (Load balancer logs? Server side metrics? Client instrumentation?)
If using percentile: which percentile?

Write it as a sentence: "SLI: the fraction of valid events that were good, measured at vantage point."

At this stage you do not need to know the number, you are writing the formula, not reporting today's value. (You will measure the actual value after you instrument this properly, which is rung 3's work.)

Step 3: Measure your baseline.

Before choosing an SLO target, look at your SLI over recent history, ideally the last 90 days, minimum 30. What has your actual measurement been? What is the best month? The worst month? The typical month?

If you do not have this data yet, note that gap. You cannot responsibly set a target without measurement. (In an emergency, make your best estimate and flag it as provisional.)

Step 4: Write the SLO.

Armed with your baseline, choose:
A target: slightly above your natural performance, anchored to what users actually need. Write it as a threshold: "at least X%," "below Y ms."
A window: rolling 28 days or 30 days is common for most web services. Calendar month is simpler to explain but resets abruptly.

Write it: "SLO: SLI must be target over a rolling 28 day / calendar monthly window."

Step 5: Set the SLA (if applicable).

Ask: does an external customer have a contract that should include a reliability commitment for this service? If not, stop here, internal services often have no SLA and that is correct.

If yes:
Look at your historical SLI and find a threshold meaningfully below your SLO target.
Define the consequence: service credits, refund percentage, termination rights, this is typically worked out with legal and commercial teams, not by engineers alone.
Write it: "SLA: SLI will be at least lower threshold in each calendar month / rolling period. If not met: consequence."

The SLA threshold must be below the SLO target. If they are equal or the SLA is tighter, revise one of them.

Step 6: Sanity check the three together.

Read all three aloud in sequence:
"We measure reliability as SLI."
"We aim for SLO target internally, if we miss this, we know before it becomes a customer problem."
"We promise customers SLA target, we only breach this after we have already missed our own SLO."

Does the SLA give you meaningful headroom relative to the SLO? If not, adjust. Does the SLO feel achievable given your baseline? If not, adjust the target or invest in reliability work before committing.

Produce the artifact.

Here is the three line artifact template. Fill in the brackets for your service.

A filled in example for a fictional checkout service:

Notice in this example: the SLO target (99.5%) sits above the historical worst month (99.3%), meaning the team is committing to doing slightly better than their worst self without pretending to be perfect. The SLA target (99.0%) is comfortably below the worst recorded month, meaning even a historically bad period would not breach the contract. The headroom (0.5 percentage points) is not enormous, but it is enough that routine bad weeks do not immediately become contractual crises.

For latency, the same structure applies, with the SLI expressed as a percentile and the target as a time threshold:

Pitfalls.

Pitfall 1: Using the three terms interchangeably.
The tell: your team uses "SLA" to mean "our reliability target," then later uses "SLO" to mean "what we promised customers," then uses "SLI" in a sentence that sounds more like a target than a measurement. Every conversation requires renegotiating what the words mean.
Fix: establish a shared glossary at the start of any reliability work. When someone says "we need to improve our SLA," ask them which of the three they mean. Redirect to the precise term. This feels pedantic for about two weeks; after that, the conversations get materially faster.

Pitfall 2: Setting the SLA equal to the SLO.
The tell: the reliability commitment you promise customers is exactly the same number as the internal target you are aiming for. There is no buffer, no warning layer.
Fix: the SLA must be meaningfully below the SLO. If you feel that customers "deserve" the higher number, reconsider, customers deserve reliable service, not a tighter contract that you will breach more often. A service that consistently delivers 99.7% against a 99.5% SLO is more valuable than one that struggles at 99.3% against a 99.5% SLA. The gap is not dishonesty; it is engineering honesty about variance.

Pitfall 3: Promising an SLA with no SLO behind it.
The tell: your sales or legal team has included a reliability clause in customer contracts, but the engineering team has no monitoring target, no error budget, and no process that would alert them if the service were heading toward a breach.
Fix: before any SLA goes into a customer contract, the engineering team needs an SLO and the tooling to track it. The SLA is the output of a reliability program, not the start of one. If you are already in this situation, build the SLO machinery immediately, you are flying blind over an obligation.

Pitfall 4: Treating the SLA as the goal.
The tell: engineers say things like "we just need to stay above 99.9%" where 99.9% is the SLA threshold. No one is aiming for or tracking the SLO, which sits above it. The internal target is invisible.
Fix: the SLA is the floor you must not fall through, not the ceiling you are trying to reach. The SLO is the actual engineering goal. If the team is only looking at the SLA threshold, they will trend toward just barely meeting it, which means they are chronically close to contractual breach. Aim at the SLO; use the SLA as a backstop.

Pitfall 5: Copying a competitor's nines without measuring your own baseline.
The tell: "Competitor X offers 99.99% availability, so we should too." The team sets an SLO (or worse, an SLA) at 99.99% without any data on what their actual service delivers.
Fix: your SLO and SLA must be grounded in measured reality, not competitive positioning. If your service actually delivers 99.6% availability, you cannot bolt on a 99.99% commitment without massive infrastructure investment. Start by measuring your SLI for a meaningful period, then set targets that your system can actually hit, then invest to close any gap between what you can deliver and what the market expects.

Pitfall 6: Having an SLI with no explicit exclusions.
The tell: your availability SLI formula is "fraction of requests that got a good response," but no one has specified whether health checks, synthetic probes, requests during planned maintenance, and requests to deprecated endpoints are included. Two engineers compute different numbers from the same raw data.
Fix: every SLI definition must include explicit exclusions. This is foundational for the SLI to be useful as the basis for an SLO or SLA. (Writing a precise SLI is the subject of rung 3, but even at rung 2, note the gap and plan to close it.)

Terms used.
Service Level Indicator (SLI): A quantitative measurement of some aspect of your service's behavior, typically a ratio of good events to valid events, or a percentile of a measured quantity. It is a fact about what the system is actually doing, not a target.
Service Level Objective (SLO): An internal target for an SLI over a defined measurement window. It is a decision made by the engineering team (often with product and business input) about the standard the service should meet. Missing an SLO triggers internal processes; it has no direct contractual consequence.
Service Level Agreement (SLA): An external contract between a service provider and a customer specifying a reliability commitment and the consequences if that commitment is not met. Consequences typically include service credits, refunds, or other remedies. SLAs are usually set at a lower threshold than the corresponding SLO.
Availability SLI: An SLI that measures the fraction of valid requests that received a successful (good) response, typically within some latency threshold.
Latency SLI: An SLI that measures how quickly the service responded, typically expressed as a percentile (p99, p99.9) of response times for valid requests.
Good events: Requests or operations that met all success criteria, the numerator of an SLI ratio.
Valid events: Requests or operations that should be counted when measuring the SLI, the denominator. Explicitly excludes events that are not meaningful measures of user experience (health checks, synthetic probes, requests during maintenance windows).
SLO target: The threshold an SLI must meet to satisfy the SLO, for example, "at least 99.5%" for an availability SLI.
Measured baseline: The historical record of what an SLI has actually measured over a meaningful period (typically 30, 90 days). A responsible SLO target is anchored to the measured baseline.
Measurement window: The period over which an SLO is evaluated, for example, "any rolling 28 day period" or "each calendar month."
Rolling window: A measurement window that is always evaluated against the last N days from today, sliding forward continuously. Smoother than a calendar window; harder to game.
Calendar window: A measurement window that resets at the beginning of each calendar month (or quarter). Simpler to explain; resets abruptly, which can create perverse incentives at month boundaries.
Reliability as a product feature: The framing that reliability, like latency, throughput, or correctness, is a dimension of product quality that users experience and that deserves the same deliberate attention as features.
Number of nines: A shorthand for availability targets: 99% = "two nines," 99.9% = "three nines," 99.99% = "four nines." The jump from three to four nines reduces allowed downtime per month from roughly 43 minutes to roughly 4 minutes.
Error budget: The amount of unreliability the SLO allows over a measurement window, the complement of the SLO target. If availability must be 99.5%, then 0.5% of events may be bad. (Introduced at rung 5.)
Measurement vantage point: The location in your system from which the SLI measurement is taken, load balancer, server process, client SDK, third party synthetic probe. Different vantage points can yield different numbers for the same underlying service behavior.

Going deeper.

Read:
There is no shortage of material on SLIs, SLOs, and SLAs, but be selective. The most grounded treatment comes from teams that have operated at scale and written honestly about failure. The Google SRE book (freely available online) gives the canonical treatment; chapters on service level objectives are worth reading slowly. The follow up Workbook is more practical and has concrete worked examples for writing SLIs. Reading either without also reading your own service's monitoring data is only half useful, the value comes from applying the concepts to your own system while they are fresh.

Practice:
Take a service you currently operate. Even if you have no formal SLO or SLA, you have some implicit sense of when it is "working" and when it is "broken." Try to write that sense down as an SLI: what exactly are you measuring, and what makes an event good versus bad? Then write a three line artifact using the template in this lesson. Do not worry about whether the numbers are right yet, the goal at this stage is to practice making implicit assumptions explicit.

Bridge to Rung 3:
You now have a working mental model of what an SLI, SLO, and SLA are and how they relate. The next weakness you have is probably this: the SLI definition you wrote is likely ambiguous in ways you have not noticed yet. What counts as a valid event, exactly? When a request times out at the client before the server responds, is that a bad event or an excluded event? What if a downstream dependency was the one that failed? What does "good" mean for a write operation that partially succeeded?

Rung 3 is about writing an SLI precisely enough that two engineers, given the same raw event data, compute the same number independently. It covers percentile vs mean, health check exclusions, measurement vantage point, and how to handle edge cases. Until your SLI definition passes that two engineer test, your SLO and SLA are built on sand.


Part 7. Writing A Good Sli.

L03, Writing an SLI That Measures the User's Experience.
The measurement is the argument: a vague reliability wish produces arguments; a precise SLI specification produces a number everyone can audit.

Tier: Novice Lesson handle: A complete SLI specification for one user journey: event definition, good criteria with thresholds, valid set with exclusions, percentile choice, and measurement vantage point.

Intuition.

Picture a referee watching a soccer match. Their job is not to have a feeling about whether things went well. Their job is to apply an exact, pre agreed rule: the ball must completely cross the line between the posts and below the crossbar. Every pixel of the ball must be on the far side of the line. Nothing about "mostly in" or "it looked good from here." The rule is precise enough that any two referees, watching the same video frame, reach the same verdict.

An SLI is that rule for your service. Before you write one, every conversation about reliability sounds like this: "It felt slow today." "No it didn't, the dashboard looks fine." "Well, a customer complained." "Customers always complain." Nothing resolves because nothing is falsifiable. Once you have a real SLI, the conversation becomes: "The checkout latency SLI was 98.2% for the last hour." "The target is 99.5%." "We are burning budget fast. What do we do?" Two people, same number, same decision surface.

The rest of this lesson is about building the rule precisely enough that it could be evaluated by someone who has never spoken to you, just from your logs, your tracing system, or your browser telemetry.

What's Actually Happening.

The skeleton: good events over valid events.

Every SLI reduces to this fraction:

The result is a number between 0 and 1, usually expressed as a percentage. 99.3% means 99.3 out of every 100 valid events were good. Simple arithmetic, but the precision lives entirely in how carefully you defined "good" and "valid." Get either wrong and the number is lying to you, and you will not know it.

In a metrics system, that ratio is usually one query over another query, both scoped to the same window:

Step one: define the event.

The event is the atomic unit of user interaction you are measuring. This sounds obvious and turns out to be surprisingly easy to get wrong.

Ask yourself: what is the smallest thing a user does that they would notice failing? For a web API, the event is usually a single HTTP request. For a checkout flow, you might care specifically about the POST to, not every request to every endpoint. For a search feature, the event is a search query and its result set. For a batch pipeline, the event is a single job run. For a message queue consumer, the event might be a single message processed end to end.

The temptation is to define the event as "a user session" or "a visit", some big aggregate. Resist it. Aggregates are hard to count uniformly and they hide the granularity you need to diagnose problems. Pick the smallest meaningful unit of work the user sends your system, and count each instance.

One more constraint: the event must be countable from your actual data. If you cannot get a count of this event from your logs or metrics, your SLI is theoretical. You need to be able to point at a query, a metric name, a log filter, and say "that's the denominator."

Step two: define "good".

A good event is one that the user would consider successful. The word "would" is doing a lot of work. You are making a judgment about the user's experience from inside the system, which means you have to pick concrete, binary criteria that proxy for user satisfaction.

The criteria need to be specific enough to evaluate without ambiguity. "The response was fast" is not a criterion. "The response was received within 300 milliseconds" is a criterion. "The response was correct" is not a criterion. "The response body contained a valid JSON object with a non empty results array, and the HTTP status was 200" is a criterion.

Most goodness criteria fall into a few buckets:

Status codes. For HTTP services, a 2xx response generally signals success. You need to decide whether 3xx counts (redirects may be fine or may be a symptom of misconfiguration), whether 4xx counts (often the client's fault, not a reliability failure, though a flood of 4xx can signal something is wrong with your input validation or your API contract), and whether 5xx always counts as bad (yes, almost always). Be explicit.

Latency threshold. Pick a number in milliseconds (or seconds) below which the response is considered timely. This number should come from user research, past behavior, or industry knowledge about the type of interaction, not from what your 99th percentile happens to be today. For interactive UI actions, humans begin to notice delay around 100ms and start abandoning around 1 second. For background jobs or data exports, tolerances are much longer. The point is to choose a threshold with a reason, not a guess.

Correctness checks. For some services, a successful status code is not enough. A search service could return 200 with an empty results list when it should not. A payment service could return 200 with the wrong charge amount. A recommendations service could return 200 with a completely stale model. Correctness criteria require you to actually inspect the response body or compare it against a reference, which is expensive but sometimes the only honest measure. Be specific: "response body JSON validates against schema X" or "returned item count is greater than zero when the query term has known results."

Freshness bounds. For services that serve data rather than compute results on demand, a caching layer, a data pipeline output, a read replica, freshness matters. A user querying "what's my current balance" expects data that is no more than a few seconds old. An analytics dashboard might tolerate data that is hours old. The freshness SLI measures whether the data the user received was within the agreed staleness bound, not just whether the request succeeded.

Write these criteria as a bulleted list you could hand to an engineer who has never worked on your service, and they should be able to write the log filter that computes the SLI from scratch.

Step three: define the valid set (and the exclusions).

The denominator is as important as the numerator. The valid set is everything you are willing to be held accountable for. Get this wrong and you are lying, either flattering yourself or penalizing yourself unnecessarily.

The most common exclusions, and why they matter:

Health checks and synthetic monitors. Every load balancer, every Kubernetes liveness probe, every uptime monitor hits your service constantly. These are not user interactions. If they fail, say because you restart a pod, they look like a huge spike of failures, but no user experienced anything. Including them inflates your denominator and makes outages look worse than they are from a user perspective. Exclude them by user agent, by source IP range, or by endpoint path.

Client cancelled requests. When a user navigates away before the response arrives, their browser sends a connection reset. Your server logs this as an error or an incomplete response. But the user cancelled, they do not care about the response anymore. Counting these as failures is unfair to your service and muddies the picture. Filter them by the TCP RST signal or the specific log code your server emits for client side disconnects.

Non user traffic. Internal services calling your API, developer load tests, CI pipelines hitting your staging endpoint that happens to point at production, data migration scripts, none of these represent user interactions. Identify them by authenticated identity, by a test header, or by IP range, and exclude them.

Known invalid inputs. If a request is malformed in a way that makes it categorically impossible to serve, missing a required authentication token, requesting a resource that definitionally does not exist, a 4xx response is correct behavior, not a reliability failure. Whether to exclude these depends on your service contract. If your API guarantees that authenticated users will never receive 4xx, include them. If 4xx is expected for unauthenticated requests, exclude them.

The discipline here is to exclude things that would produce false signals, either false failures (you are blamed for something you cannot fix) or false successes (you look reliable while users suffer). When in doubt, write down the reason for each exclusion. "We exclude health checks because they are not user interactions" is a complete reason. "We exclude 5xx responses from the payment provider because they represent an upstream failure, not ours" requires more scrutiny, you are responsible for your user's experience even when a dependency fails.

The SLI category menu.

There are six recognized categories of SLI. Most non trivial services need two or three; most services do not need all six.

Availability. The most fundamental: was the service reachable and did it respond at all? An availability SLI usually counts 2xx responses divided by all non excluded requests. This is the SLI everyone starts with, but it is often not enough on its own. A service can be perfectly available while being so slow that users give up.

Latency. How long did it take? This is the second SLI almost every interactive service needs. Covered in depth in the percentile section below.

Correctness. Did the response contain the right data? The hardest SLI to measure because it requires semantic knowledge of what "right" means, but the most important for data serving systems. A financial reporting service that returns 200 with wrong numbers is worse than one that returns 500.

Freshness. How old was the data? Relevant for any system that caches, replicates, or pipelines data. The SLI measures what fraction of responses delivered data that was within the agreed staleness bound.

Throughput. Did the service handle the required volume? Relevant for streaming systems, batch processors, and high volume ingest pipelines. The event here might be "did the service process at least N messages per second during this window?" rather than a per request ratio.

Durability. For storage systems: is the data still there when retrieved? A durability SLI measures what fraction of data written to the system can be successfully read back over time. This is the SLI that matters for databases, object stores, and backup systems. It is rare to measure continuously, usually sampled.

Pick the categories that correspond to the user complaints you most dread. If users complain about slowness, add a latency SLI. If they complain about stale prices, add a freshness SLI. Do not add a category you have no mechanism to measure.

Latency must be a percentile, not a mean.

This is one of the most important ideas in the whole field of reliability measurement, and it is worth dwelling on.

The arithmetic mean of a latency distribution is almost always misleading. Here is why. Suppose you have 1,000 requests in one minute. Nine hundred of them respond in 50ms. The remaining 100 take 4,000ms. The mean is: (900 no 50 + 100 no 4000) / 1000 = (45,000 + 400,000) / 1000 = 445ms. That sounds slow but vague. Now look at the percentile picture: p50 is 50ms, p90 is 50ms, p99 is 4,000ms.

The mean told you "a bit slow." The p99 told you "one in a hundred users waited four full seconds." Those are completely different operational realities. The users experiencing 4,000ms latency are disproportionately likely to be your highest traffic users (who make more requests and thus hit more of the distribution), users on slow networks (who already have less tolerance), and users deep in long user sessions (who are invested and will remember). The mean obscured their experience entirely.

The p99 latency is the latency at or below which 99% of requests are served. The p99.9 (sometimes written p999) is the threshold below which 99.9% of requests fall, only one in a thousand is slower. Which percentile to choose depends on your context:
p50: the median experience. Good as a sanity check. Bad as an SLI because it hides half of all user requests.
p90 or p95: a reasonable choice for services where you want to capture "most users" without being dominated by extreme outliers. Often used for bulk data endpoints.
p99: the standard for interactive services. Captures the slow tail that the mean hides while being stable enough to alert on.
p99.9: for latency sensitive services where even one in a thousand slow responses is damaging, payment flows, authentication, real time collaboration. Can be noisy at low traffic volumes.

The choice of percentile belongs in the SLI spec. "Response latency" is not a complete SLI. "The fraction of requests with response latency at or below 400ms, measured at p99" is a complete SLI.

One practical note: at low traffic volumes, high percentile measurements become statistically fragile. If you handle 100 requests per minute, your p99 is computed from a single data point, which can swing wildly from minute to minute. In this case, either aggregate over a longer window before computing percentiles, or use p90 instead. Write down which choice you made and why.

Vantage point changes truth.

Where you measure is as important as what you measure. The same system can show completely different numbers depending on where the measurement is taken.

Load balancer / reverse proxy. Measuring at the edge of your infrastructure is common and easy, most load balancers emit access logs with status codes and latency. But this vantage point is blind to anything that happens between the user's browser and your load balancer: DNS resolution time, TCP handshake time, TLS negotiation, network transit across ISPs, CDN behavior, last mile connectivity. A user on a slow mobile network in a rural area may experience 2 seconds of overhead before your load balancer even sees the request. Your load balancer logs will show 80ms response time and you will consider yourself in good shape. The user will have experienced 2.08 seconds.

Server side instrumentation. Measuring inside your application code, at the handler level, before and after business logic, gives you the most control and the most detail. You can measure the time your code actually consumed, tag measurements with request attributes, and emit correctness and freshness signals that no infrastructure layer could produce. The blind spots: everything outside the application process (network, load balancer, client side rendering) is invisible.

Real user monitoring (RUM). Measuring from JavaScript running in the user's browser, or from a native SDK in a mobile app, captures the true end to end experience: DNS, TCP, TLS, server processing, network transit back, and browser render time all included. This is the most honest picture of what the user experienced. The tradeoffs: it requires shipping instrumentation code to clients; it introduces noise from user device diversity (slow phones, ad blockers, background tabs); it requires sampling at scale; and it depends on the user's browser executing the instrumentation correctly, which does not always happen (page abandonment before load, JS errors, privacy extensions).

No single vantage point is right for every situation. A common pattern is to use server side or load balancer measurements as the primary SLI (because it is reliable and consistent) while using RUM as a secondary signal to sanity check whether server side latency actually predicts the user experience. If your server side p99 is 200ms but your RUM p75 is 1,500ms, something is consuming time between your server and the user, and your server side SLI is flattering you.

The most important rule: pick one vantage point per SLI and document it. Do not blend measurements from multiple vantage points into one ratio, you will not know what you are measuring.

The Workflow (copy this).

Follow these seven steps, in order, every time you write a new SLI.

Step 1: Name the user journey.
Write one sentence: "A user does X." Not "the system does X", always frame it from the user's perspective. "A user submits a checkout form and receives an order confirmation" is a journey. "The order service processes a POST request" is a system description.

Step 2: Identify the event.
What is the smallest measurable unit of this journey? For the checkout example: one HTTP POST to. Write down: what system emits a record of this event? (load balancer access log, application trace, etc.) Can you query a count of this event right now? If not, you do not yet have a measurable event.

Step 3: Write the good criteria.
Fill in the blanks: "An event is good if status code condition AND latency condition AND optional correctness condition." Use concrete numbers. Cite the source of each threshold, "300ms based on prior p95 behavior" or "200ms based on user research showing abandonment above 300ms." Every criterion should be individually testable.

Step 4: Write the valid set exclusions.
List every category of request you are excluding from the denominator. For each exclusion, write one sentence justifying it. If you cannot justify an exclusion, include it. Common starting list: health checks, synthetic monitors, client cancels, internal service accounts, known load test traffic.

Step 5: Choose the percentile.
For latency SLIs only. State which percentile and why. If traffic volume is low, acknowledge that and state the aggregation window.

Step 6: Choose the vantage point.
Name exactly where you are measuring. "Application server handler, before response is written to the socket" or "AWS ALB access logs" or "JavaScript Navigation Timing API via our analytics endpoint." One vantage point. One sentence justifying the choice.

Step 7: Write the one paragraph spec.
Combine steps 1 6 into a single written paragraph (template below). Review it with the team. If two engineers read it and compute different numbers from the same logs, it is not precise enough, revise.

Produce the Artifact.

Copy this template and fill it in for your user journey. Every bracketed field is mandatory.

Here is a filled in example for a search feature:

This is the artifact you produce at the end of this lesson. One spec per journey. If your service has three user journeys (search, checkout, account settings), you write three specs.

Pitfalls.

Pitfall 1: Measuring the mean instead of a percentile.
The tell: your latency SLI reads "average response time under 200ms." The mean is smooth, rarely alarming, and systematically hides your worst performing users. A service with a mean of 180ms can have a p99 of 3,000ms.
Fix: Replace every "average" with a percentile. Choose p99 as the default unless you have a reason to go higher or lower. Add the threshold to the SLI spec explicitly.

Pitfall 2: Forgetting the valid set exclusions.
The tell: your SLI drops dramatically every time you deploy, even during off hours with no user traffic, because Kubernetes readiness probes fire against the new pod during startup and log failures.
Fix: Audit your access logs before writing the SLI. Count how many requests come from non user sources. List them, exclude them, and document why. Revisit the exclusion list whenever you add a new infrastructure component.

Pitfall 3: Measuring infrastructure metrics instead of user outcomes.
The tell: your SLI is "CPU utilization under 70%" or "database connection pool less than 80% full." These are cause metrics, not outcome metrics. CPU can be at 30% while every user request is timing out (because the database is down). A full connection pool might be invisible to users if the queue drains in time.
Fix: Start from the user journey. Ask "what would a user notice going wrong?" and measure that. Infrastructure metrics belong on dashboards and runbooks, not SLIs.

Pitfall 4: One giant SLI for the whole service.
The tell: you have a single SLI called "API availability" that aggregates every endpoint in your application. The SLI stays above target because your high volume cheap endpoints (health checks, static assets, analytics pings) dominate the denominator, drowning out failures in the critical checkout or authentication paths.
Fix: Write per journey SLIs. The checkout SLI, the login SLI, the search SLI, each measured separately. Aggregate them for executive reporting, but keep them separate for alerting and diagnosis.

Pitfall 5: Choosing a vantage point that flatters the number.
The tell: your load balancer SLI shows 99.9% availability and sub 100ms latency. Support tickets show users complaining about frequent timeouts. The gap is explained by network and client side overhead your vantage point cannot see.
Fix: Cross reference your server side SLI with at least one alternative signal, RUM, client side SDK measurements, or CDN logs, on a regular cadence. If they diverge significantly, investigate. When server side and user side measures agree, you can trust the server side number. When they disagree, the user side number is usually closer to the truth.

Pitfall 6: Pulling thresholds from thin air.
The tell: "We set the latency threshold at 200ms because it felt reasonable", with no reference to historical data, user research, or business requirements. The threshold is either too tight (you are perpetually out of SLO on perfectly acceptable service) or too loose (users are suffering but the SLI says you are fine).
Fix: Set thresholds by looking at at least two inputs: what your service actually achieves on a typical healthy day (the measured baseline), and what users or the business considers acceptable. If you have no user research, industry conventions for interactive web services are a reasonable starting point. Document the source of every threshold.

Terms Used.
Service Level Indicator (SLI): A quantitative measure of service behavior, expressed as the ratio of good events to valid events. The instrument that produces the number you compare against your SLO.
Good events: Events that meet all specified criteria for a successful user interaction, the numerator of the SLI ratio.
Valid events: The complete set of events the SLI is accountable for, the denominator. Defined by including all user interactions and explicitly excluding non user traffic, health checks, and client cancellations.
Availability SLI: An SLI measuring what fraction of requests received a successful response (typically non 5xx status code).
Latency SLI: An SLI measuring what fraction of requests were served within a specified time threshold, expressed at a chosen percentile.
Correctness SLI: An SLI measuring what fraction of responses contained semantically correct data, not just a successful status code.
Freshness SLI: An SLI measuring what fraction of responses contained data within an agreed staleness bound.
Throughput SLI: An SLI measuring whether the service handled the required volume of work within a period.
Durability SLI: An SLI measuring what fraction of data written to a storage system can be successfully retrieved.
Percentile (p99, p99.9): A value below which a given percentage of observations fall. p99 latency is the value below which 99% of request latencies fall; only 1% of requests are slower.
Mean vs percentile: The arithmetic mean averages all values and is pulled toward outliers but does not reveal their magnitude; percentiles show the actual distribution shape and expose the slow tail the mean hides.
Long tail: The portion of a latency distribution at the high end, the slowest requests. Often experienced by a small fraction of users but a disproportionately impactful one.
Measurement vantage point: The layer in the system stack where a measurement is taken. Different vantage points capture different portions of the user experience; no single vantage point captures everything.
Real user monitoring (RUM): Measurement of service behavior as experienced by actual user devices, browsers or mobile apps, capturing the full end to end latency including network transit, DNS, and rendering.
Health check exclusion: The practice of removing load balancer health probes and synthetic monitors from the valid set because they are not user interactions and their failures do not represent user impact.
SLO target: The threshold value the SLI must stay above to be considered in compliance, set in rung 4, not rung 3.
Measured baseline: The historical distribution of SLI values during normal, healthy operation, the empirical foundation for setting a defensible threshold.

Going Deeper.

Read: The Google SRE Book (freely available online) chapter on Service Level Objectives describes the good events over valid events model in detail and provides worked examples from Google's production services.

Practice: Pick one user journey in a service you work on. Open the access logs or tracing tool. Write down the first draft of the good criteria and valid set exclusions by auditing the actual log lines, look for health checks, 4xx patterns, client cancels. See if you can write a query that computes a preliminary SLI value from the last 24 hours of data. Do not worry about whether the threshold is right yet.

Reflect: Ask yourself: if someone doubled the traffic to this service tomorrow, would the percentile measurement I chose still be statistically stable? If not, what would you change?

Bridge to Rung 4: You now have a precise, computable SLI. It tells you what the measurement is. What it does not tell you is whether the current value is good enough, what level of reliability the business actually needs, or how long a window you should measure over to make the number meaningful. Rung 4, Choosing a Target and Sizing the Window, takes your SLI spec and answers those questions: how to set a defensible SLO target anchored to measured reality, and how the shape and length of the measurement window changes both what you can catch and what commitments you can make.


Part 8. Target And Window.

Rung 4, Choosing a Target and Sizing the Window.
A target you've never hit is not a target, it's a wish: set your SLO from measured reality, pick a window whose shape drives the right incentives, then translate the number into concrete allowed failure.

Tier: Novice Lesson handle: A justified SLO target and window for one SLI: measured baseline, window length and rolling/calendar choice with its incentive, and the concrete allowed failure amount.

Intuition.

Picture yourself signing up for a marathon. You've been running for three months. Your best long run was two hours and forty minutes. Your coach asks: "What's your race day goal?"

Two kinds of people answer that question.

The first kind says "Sub three hours sounds good. That's a round number. That's the kind of time a real runner posts." They've never run three hours. They just like how it sounds on a race bib. They will almost certainly blow up at mile eighteen, walk the last eight miles, and cross the line in three hours forty five, demoralized, injured, and no clearer on whether their training is actually working.

The second kind pulls out a training log. Their last four long runs were 2:38, 2:41, 2:44, 2:40. Consistent. They say: "I'll target 2:35, a small stretch below my sustained pace. If I hit it, I'll tighten to 2:30 next season." They set a goal they're already almost achieving, with a little room to grow. They cross the line at 2:34. They have real data. They tighten.

SLO targets work identically. The "four nines" crowd is runner number one. The engineering team that instruments their SLI, watches it for a few weeks, and sets the target just below sustained measured performance is runner number two.

The window is the length of the marathon course. A 5K (short window) tells you a lot about today, but one bad hill poisons your average, and by tomorrow you've forgotten it. A full marathon (long window) is stable and meaningful, but a cramp at mile five still hurts your average at mile twenty six.

And then there's the shape of the course. A rolling window is like running on a treadmill that continuously scrolls forward, yesterday always falls off the back as today gets added to the front. A calendar window is like a race that resets at midnight on the first of every month: whatever you did on January 31st is gone on February 1st. That reset creates a strange incentive. We'll come back to it.

What's actually happening.

Why measured reality beats aspiration.

When you instrument an SLI, say, the fraction of API requests that return a successful response within 500 ms, you get a number. Not a target. A measurement. Over a few weeks that measurement settles into a range. Maybe it's 99.92% on a normal day, 99.85% during a weekly batch job, and 99.97% in the small hours.

That range is your baseline. It is the most important input to your SLO, and it is almost never consulted by teams setting SLOs for the first time.

If your sustained measured performance is 99.92%, setting a target of 99.99% does not make your service more reliable. It makes your error budget perpetually exhausted before you've done anything wrong. Every week you'll be "in violation" of an SLO you have no plausible path to meeting this quarter. The target loses credibility. Teams stop looking at it.

If instead you set the target at 99.9%, just below your typical worst week, you are setting a commitment you can keep right now. Your budget stays healthy during normal operations. When something unusual happens and performance degrades to 99.88%, you notice, because you actually crossed a line you can normally stay above. The alert means something.

The right target is not "the number that sounds impressive." It is "the number that separates normal operations from genuine degradation."

Tightening over time is the whole point.

Setting the target from baseline is not the same as declaring victory. The baseline is your starting line. Over the next quarter, you work to eliminate the sources of badness, the weekly batch job that spikes latency, the memory leak that causes a restart every ten days, the third party dependency whose errors you're absorbing into your own SLI. As you fix those, the baseline improves. Then you tighten the target to match.

A target is a commitment you can keep this quarter, not a billboard about your ambitions. Tightening it over time is how you make real progress: you have evidence the improvement is durable before you commit to maintaining it.

The window lever.

The measurement window is a dial with two independent settings: length and shape.

Length controls how sensitive the SLO is to events over time.

A short window, say, seven days, reacts quickly. If you have a bad afternoon, it shows up fast and dominates your compliance for several days. That sounds good, fast feedback, but it means a single unusual event can put you in apparent violation before you've had a chance to respond and recover. It also means the window forgets quickly. That three hour outage from ten days ago is completely invisible. Teams often find this either produces alert fatigue (everything's always in violation because the window is small and unforgiving) or false complacency (disaster from two weeks ago is already gone).

A long window, twenty eight or thirty days, smooths out noise. A bad afternoon degrades your monthly compliance number by a much smaller fraction. You don't panic. But the flip side is that bad events linger. An outage on the second of the month is still weighing on your compliance on the twenty eighth. The window's sluggishness works against you when you're trying to confirm that a fix actually worked, you may have fixed the root cause two weeks ago, but the window still shows you partially in violation.

Twenty eight days (four weeks, often aligned with billing cycles) is a common default for services with real user facing SLAs. It matches the rhythm at which most businesses think about reliability commitments to customers. It's resistant to noise without being so long that it completely hides month scale trends.

There's no universally right window length. The question is: how quickly does the business need to know about a sustained degradation? And how much do you want individual bad days to dominate the signal?

Shape controls the incentive structure.

A rolling window is continuous. "The last 28 days" means today's data is always part of the calculation, yesterday's data is still in it, and data from 29 days ago just dropped off the back. The window rolls forward constantly. There is no reset.

A calendar window resets on a fixed boundary, usually the first of the month. Whatever happened in January is gone on February 1st regardless of how bad it was. New month, fresh slate.

Calendar windows create an insidious incentive. Suppose it's the twenty second of the month and your error budget is nearly exhausted. You have eight days left in the month. If you ship a risky deployment and it causes an incident, you burn the last of the budget and potentially blow the SLO, but in eight days, you reset. The rational (if perverse) response is: push everything risky into the last week of the month. If it goes wrong, the calendar bails you out.

Rolling windows eliminate this incentive. There is no amnesty at midnight on the first. A bad day's badness lingers in the window for its full length no matter when in the month it happened. Teams that have moved from calendar to rolling windows often report that end of month cowboy deploys simply stop, the incentive to coast is gone.

The conventional wisdom in reliability engineering has moved toward rolling windows for this reason. Calendar windows still appear in contractual SLAs (because billing cycles are calendar aligned and legal teams are comfortable with them), but the internal SLO that your team actually manages against should usually be rolling.

Translating a target into allowed failure.

This is arithmetic, and it's worth doing explicitly every time you set a target, because the raw number is easy to misread.

A target expressed as a percentage has a direct translation to allowed failure over the window.

For a 28 day window:
28 days no 24 hours no 60 minutes = 40,320 minutes of total time in the window.
An SLO of 99.9% means you are allowed 0.1% of time to be "bad."
0.001 no 40,320 = 40.32 minutes of allowed bad time per 28 day window.

That's it. Forty minutes. Per month. If your service suffers a single incident that takes forty five minutes to resolve, you've blown your monthly allowance. If you deploy three times per week and each deploy has a one minute window of elevated error rate during restarts, you burn about twelve minutes in a typical four week period, leaving you twenty eight minutes for actual incidents.

Do the same math for requests if your SLI is event based rather than time based. If you handle ten million requests per day over a 28 day window, that's 280 million total requests. At 99.9%, you're allowed 280,000 bad requests in the window. That sounds large, until you realize a single bad deploy that fails one in ten requests for two minutes at peak traffic can burn tens of thousands of them.

The act of translating the percentage into a concrete count or duration almost always produces a reaction. Sometimes: "That's way tighter than I realized. We'd never survive this." Sometimes: "That's surprisingly generous. We could handle a real incident and still be fine." Either reaction is useful. That's the sanity check.

The two direction sanity check.

Before you commit to a target, ask two questions in sequence.

First: can the business survive the allowed failure? If your SLO translates to forty minutes of badness per month, is there a credible scenario where forty one minutes of badness causes serious harm to customers or revenue? If yes, your target is too loose, tighten it. If no, you have a realistic target that leaves room to operate.

Second: can the team actually achieve this target? Have you sustained this level of performance over the last few months? If your measured baseline is 99.92% and you're proposing 99.9%, you are well within proven territory. If your baseline is 99.5% and you're proposing 99.9%, you are proposing a five fold reduction in badness that requires real infrastructure work first, work that should be scoped and scheduled before the target is formally adopted.

Both sanity checks have to pass. A target that is fine for the business but impossible for the team produces the same outcome as an aspirational billboard: it's ignored after the first week it's blown.

The relationship to SLAs.

If your service has a contractual SLA with customers, a promise with consequences, typically financial, the SLO should sit above it with a buffer. This was covered in Rung 2, but it's worth reinforcing here: the SLO is the internal tripwire. The SLA is the external commitment. The buffer between them is the space in which your team can notice a problem, respond, fix it, and confirm recovery, before you've broken a promise to a paying customer.

How large should the buffer be? It depends on your incident response time. If your team can typically detect and resolve reliability events within a few hours, a day or two of SLO to SLA buffer is often enough for a monthly window. The point is that the numbers are not the same, and the SLO is always the more stringent one.

The workflow (copy this).

Follow these steps in order for one SLI you want to formalize into a full SLO.

Step 1: Pull measured performance for the last four to eight weeks.
Look at the SLI you defined in Rung 3. What is its actual measured value? Not "what do we think it is", what does the data say? Pull daily or weekly aggregates. Find the range: typical day, best week, worst week.

Step 2: Identify the sustained floor.
The sustained floor is the worst performance level your service reliably maintains during normal operations, not your peak disaster, but your reliable bad week. Draw a line there. That is roughly where your SLO target should sit.

Step 3: Set the target at or just below the sustained floor.
Give yourself a small margin below the floor. Not so much that the SLO is trivially comfortable, but enough that a single rough day doesn't blow it. You want the SLO to be achievable with current infrastructure, not aspirational.

Step 4: Choose window length.
Default to 28 days unless you have a strong reason otherwise. Consider: how often does the business think about reliability? What billing cycle do your customer SLAs follow? A shorter window (7 days) may make sense for very fast moving services where a month of history is irrelevant. A longer window (90 days) may make sense for very stable services where monthly noise is too loud.

Step 5: Choose rolling or calendar.
Choose rolling unless a contractual or legal constraint forces calendar. Document why if you choose calendar, because you'll need to actively counter the coast at month end incentive.

Step 6: Translate the target into concrete allowed failure.
Do the arithmetic. For a time based SLI: minutes in window no (1 SLO target). For an event based SLI: events in window no (1 SLO target). Write both numbers down.

Step 7: Run the two direction sanity check.
Can the business survive that failure amount? Can the team achieve the target? If either check fails, adjust the target and re translate.

Step 8: Document the justification.
Write one short paragraph that says: measured baseline was X, we set the target at Y because Z, we chose a W day rolling window because V, and the allowed failure translates to roughly N minutes or M requests per window.

Step 9: Set a review date.
SLOs should be reviewed quarterly, or after any significant architectural change. Calendar the review now.

Produce the artifact.

Fill every field. Leave none blank, a blank field is an assumption you haven't examined.

Pitfalls.

Pitfall 1: The aspirational round number
The tell: Your target is 99.9% or 99.99% and when asked why, the answer is "that's what good services have" or "our VP wanted four nines." No one has checked whether the service has ever sustained that level.
Fix: Pull four weeks of measured SLI data before you write a single digit into the target field. The target must be justifiable from data, not from aesthetics. If four nines is genuinely where your baseline sits, great, write that down as the justification. If it's not, you're writing fiction.

Pitfall 2: Window too short, noise becomes signal
The tell: You set a 3 day or 7 day window and now the on call team is getting SLO burn alerts every Tuesday because of a known maintenance window, and again every Friday because traffic is lower and statistical noise dominates at small denominators.
Fix: Lengthen the window. A short window has real uses, fast feedback during an active incident, but as the governing window for your SLO, it will produce alert fatigue and cause teams to start ignoring the budget entirely. 28 days is a reasonable default for most user facing services.

Pitfall 3: Window too long, slow to learn, slow to act
The tell: You set a 90 day window because it "smooths out noise." Now your SLO compliance number barely moves after incidents, and engineers have stopped looking at it because it never seems urgent until suddenly you realize the entire quarter is shot.
Fix: The window should be long enough to be stable, short enough to be actionable. If a major incident today wouldn't meaningfully move your compliance number for weeks, the window is too long to drive behavior. 28 30 days hits the sweet spot for most services.

Pitfall 4: Calendar window coasting
The tell: Your deploy frequency mysteriously spikes in the last four days of every month. Post incident reviews note that the month's error budget was already spent before the incident that finally got escalated.
Fix: Switch to a rolling window. If you can't (contractual constraints), at minimum make the coast at month end incentive visible, put the budget remaining and days remaining both on the team dashboard, so the "eight days left, budget nearly spent" situation is obvious to everyone, not just someone who goes looking for it.

Pitfall 5: Setting a target you have never hit
The tell: You measure baseline, find you've been running at 99.5%, and set the target at 99.9% anyway because the business "needs" it. The error budget is blown in week one and never recovers.
Fix: Separate the target from the aspiration. The target is where you are (or just below). The aspiration is where you want to be. Write down both, but only the target goes into the SLO. Put the aspiration in the roadmap with the concrete reliability investments required to close the gap. Set the SLO to the aspiration only after you've sustained that level in production.

Pitfall 6: Translating the percentage but never asking if you can survive it
The tell: Everyone accepts 99.9% because it "sounds right," but no one does the arithmetic. Later, a forty minute incident causes a major customer escalation because it turned out that forty minutes is catastrophic for that customer's workflow, and you've now burned your entire monthly allowance in a single event.
Fix: Always do the concrete translation and then ask, out loud, whether the business can survive the allowed failure amount. If the answer is no, tighten the target. If the allowed failure is genuinely survivable, write that reasoning down, it will be useful when you're sitting in a post incident review trying to explain why an outage of this length was within acceptable bounds.

Terms used.
SLI (Service Level Indicator): The actual measured ratio of good events to valid events for a specific behavior of your service. The raw measurement, not the target.
SLO (Service Level Objective): The chosen reliability target for an SLI, expressed as a threshold the ratio must stay above over a defined window. An internal commitment the team makes to itself (and implicitly to the rest of the business).
SLO target: The specific percentage threshold in an SLO (e.g., 99.9%). The line above which the SLI ratio must stay to be "in compliance."
Measured baseline: The actual observed performance of an SLI over a recent historical period, typically the last four to eight weeks, used to anchor the SLO target in reality rather than aspiration.
Measurement window: The span of time over which SLI data is aggregated to compute compliance. Determines how quickly the SLO reacts to events and how long events linger.
Rolling window: A window that continuously advances, "the last 28 days" always means the 28 days ending right now. Events age out naturally; there is no calendar reset.
Calendar window: A window that resets on a fixed calendar boundary (typically the first of the month). Creates an incentive to take risks late in the cycle, since a reset is coming.
Allowed failure: The concrete amount of badness (minutes, requests, bytes, etc.) that the SLO permits within a window before compliance is broken. Computed as: total window size no (1 − SLO target).
Error budget: The total allowed failure for a window expressed as a resource that can be "spent" on risk, deployments, experiments, known flaky dependencies. The flip side framing of the SLO target. (Explored in depth in Rung 5.)
Number of nines: Shorthand for SLO targets expressed as 99%, 99.9%, 99.99%, etc. Often used aspirationally ("we need four nines") when it should be derived from measurement.
SLA (Service Level Agreement): A contractual commitment to customers, typically with financial consequences for breach. Should sit below the internal SLO target so the SLO triggers before the SLA is at risk.
Velocity vs reliability tradeoff: The fundamental tension between moving fast (deploying often, taking risks) and staying reliable (keeping the SLO in compliance). A healthy error budget funds velocity; an exhausted budget demands caution.
Availability SLI: A specific type of SLI measuring the fraction of time or requests for which the service is successfully responding.
Latency SLI: A specific type of SLI measuring the fraction of requests that complete within a defined latency threshold.
Percentile (p99, p99.9): A statistical threshold: p99 means 99% of measured values fall at or below this number. Used in latency SLIs to capture tail behavior rather than averages.

Going deeper.

Read: The original Google SRE Book chapter on Service Level Objectives (freely available at sre.google/sre book) covers the translation from baseline to target and the window shape tradeoffs in depth. The companion SRE Workbook adds worked examples with concrete arithmetic.

Practice: Take the SLI spec you produced in Rung 3. Pull whatever monitoring data you have for it, even a week of rough numbers is enough to start. Fill in the artifact template above. The goal is to touch every field with real data, not ideal data.

Practice: Do the allowed failure arithmetic for three different targets, one that's genuinely aspirational, one that matches your baseline, and one that's deliberately comfortable, and write down the concrete failure amounts for each. Notice how the numbers feel different when they're minutes and requests rather than percentages.

Bridge to Rung 5: You have now committed to an SLO: a target, a window, and a concrete allowed failure amount. That allowed failure amount is not a forbidden zone, it is a budget. You are permitted, by design, to burn some of it. The next rung flips the SLO from a compliance threshold into a resource your team can spend intelligently. A healthy remaining budget is permission to take risk. An exhausted budget is a signal to slow down. Rung 5 explains how that spending actually works and why it resolves the oldest conflict in software delivery.


Part 9. The Error Budget.

The Error Budget: Unreliability You're Allowed to Spend.
The central reframe: an SLO is not a line you must never cross, the gap below it is a budget of allowed failure, and remaining budget is explicit permission to take risk.

Tier: Intermediate Lesson handle: The error budget for one SLO computed two ways (allowed bad event count and equivalent downtime) plus a paragraph on a risky action you'd take with full budget and refuse with none.

Intuition.

Imagine you get paid on the first of each month, and you have a personal spending budget of one thousand dollars for discretionary purchases. You do not treat that budget as a line you must never touch. The entire point of the budget is to spend it. You buy groceries, fill the gas tank, go out to dinner. Midmonth, with six hundred dollars left, you feel confident, you might splurge on a concert ticket. With fifty dollars left and two weeks to go, you go quiet. You stop browsing. You pack lunch. You are not in trouble yet, but the signal is clear: the permission to spend freely is gone.

Now flip that frame onto your service.

Your SLO says 99.9% of requests must succeed. That means 0.1% are allowed to fail. That 0.1% is not a mistake in the SLO. It is not a sign of weakness. It is the budget, the discretionary amount of unreliability the team has explicitly decided it can spend in a given window. The whole point of the error budget is to spend it.

This is the hinge that changes how reliability work feels. Before the error budget concept, every incident triggered the same emotional response: something broke, someone is to blame, we must ensure this never happens again. The severity of a ten minute degradation at 2 AM felt identical in moral weight to a four hour outage on a Monday morning. Both were failures. Both were bad. Both demanded root cause analysis and preventive action.

After you understand error budgets, the question changes entirely. You stop asking "did something break?", of course things break, and start asking "how much did that cost, and how much is left?" A ten minute degradation that consumed two percent of a generous monthly budget is just fine. That is what the budget is for. A bad deploy that burned sixty percent of the budget in an afternoon is serious, not because the deploy was immoral, but because you now have very little runway left and the month is not over.

The emotional temperature drops. The accounting clarity rises.

What's actually happening.

From SLO to budget: the arithmetic.

The conversion from SLO to error budget is a single subtraction.

If your SLO is 99.9%, then your allowed failure rate is 100% minus 99.9%, which is 0.1%. That 0.1% is the budget expressed as a ratio. Everything else is just deciding what units to denominate it in.

Budget as a count of bad events. If your service handles one million requests per month, then 0.1% of one million is one thousand. You are allowed one thousand bad requests per month before you breach your SLO. Count them. When you have used nine hundred and fifty, you have fifty remaining. That number is real and countable. It can live on a dashboard. It can decrease in front of your eyes.

Budget as equivalent downtime. A 30 day month contains 43,200 minutes. 0.1% of 43,200 is 43.2 minutes. If your service is completely unavailable for 43.2 minutes spread across a month, your SLO is exactly met, not breached. This is the "minutes of downtime" framing that is easier for non engineers to grasp. It connects the abstract percentage to a concrete duration.

Both computations represent the same budget. Neither is more correct. Use whichever one makes the budget feel real and watchable for your team. Some teams use both: the event count for dashboards that engineers watch, and the minute equivalent for conversations with product managers or executives.

On a dashboard, that budget is just a small tracked object that updates as events come in:

The worked example.

Let us make this concrete with a single realistic service.

Say you run a checkout API. Over a 28 day rolling window, you observe roughly 5 million requests. Your SLO target is 99.5%, you have set it conservatively because checkout is critical but your team is small and your infrastructure has known rough edges.

Allowed failure rate: 100% minus 99.5% = 0.5%.

Allowed bad events (event count): 0.5% of 5,000,000 = 25,000 bad requests.

Allowed downtime equivalent: 28 days is 40,320 minutes. 0.5% of 40,320 = 201.6 minutes, roughly three and a half hours.

So your monthly statement reads: "We may serve up to 25,000 bad checkout requests this window before we breach our SLO. That corresponds to roughly three hours and twenty minutes of equivalent total downtime."

On day 12, a deploy went sideways for fifteen minutes. Your SLI data shows 3,200 bad requests during that window. You burned 3,200 of your 25,000. You have 21,800 remaining. Budget status: healthy. The incident was real, the customers felt it, and you owe them a postmortem. But the budget absorbs the cost, and you have plenty left.

On day 19, a database failover during a maintenance window caused intermittent errors for forty minutes. Your SLI data shows 8,500 bad requests. You burn 8,500. Balance: 13,300 remaining, roughly 53% of budget consumed with nine days left.

Now the signal changes. You are past the halfway point on budget with nearly a third of the window remaining. That is not catastrophic yet, the budget is not exhausted, but it is a meaningful signal. A prudent team starts watching more closely, maybe delays a risky schema migration, maybe holds off on a new feature that touches the checkout path.

This is the dashboard behavior. The budget is a real countable thing you watch deplete in real time, just like watching a bank account.

The power: reframing reliability versus velocity as accounting.

Before error budgets, reliability and velocity were treated as enemies. Engineering wanted to ship features fast. SRE wanted stability. Every conversation about a risky deploy was a negotiation with no shared currency. The reliability team said "this could cause an outage." The feature team said "we need this in front of customers by Thursday." Nobody could say who was right, because there was no shared unit of measurement.

The error budget provides that unit.

When the budget is full, the conversation changes completely. "We have 21,000 bad events of remaining budget. We want to do a live database migration that historically causes about 2,000 bad events. That costs us about 10% of our remaining budget. Do we want to spend that?" That is a tractable conversation. Both sides are speaking the same language.

When the budget is nearly exhausted, the conversation is also tractable but flips the other direction. "We have 400 bad events remaining and five days left in the window. That migration would cost us 2,000. We would blow the SLO. We should not do it this window." Nobody needs to argue about instincts or risk tolerance. The numbers settle it.

This is the real value of the error budget: it converts the reliability versus velocity fight from a values dispute into an accounting decision. And accounting decisions have clear answers.

Budget remaining as a permission system.

Think of remaining budget as a dial that controls how aggressively you should operate.

At full or nearly full budget, say, 90% or more of the window remaining, you have maximum permission to take risk. Ship the experimental feature. Run the chaos experiment that might take a node down. Do the risky live migration you have been putting off. Execute the infrastructure upgrade that has a real chance of causing a brief degradation. This is exactly when you should be doing these things, because if something goes wrong, you have budget to absorb the cost.

At mid budget, somewhere between roughly 40% and 90% remaining, you proceed with normal caution. Most deploys are fine. Major infrastructure changes get a closer look. You start tracking burn rate (how fast is the budget depleting, covered in rung 8) to make sure you are not on a trajectory to exhaust it before the window closes.

At low budget, under roughly 40%, and especially under 10%, the permission signal reverses. Stop non essential deploys. Freeze changes to the code paths that your SLI measures. Prioritize reliability work: fix the known flaky behavior, drain the backlog of reliability adjacent bugs, write the runbook that does not exist yet. Do not ship features into a service with nearly no error budget remaining, because a bad day could breach the SLO and that has real consequences (especially if the SLO is backed by an SLA with customer commitments).

None of these thresholds are universal laws. They are reasonable starting points that your team should tune based on how your budget actually depletes. Which brings us to rung 6: writing an error budget policy that makes these thresholds official, pre agreed, and enforceable before a crisis, not negotiated in the middle of one.

A bad deploy can burn a week's budget in ten minutes, and that is fine.

One of the most freeing realizations about error budgets is that a fast, large burn is not categorically worse than a slow, small one. Both cost the same currency.

A deploy that causes a three minute outage of completely broken responses might burn the equivalent of several days of budget in one shot. That feels alarming. But if you had four weeks of budget accumulated and this was the first incident of the window, you absorb it and move on. That is what the budget is for. The month is not ruined. Nobody is in trouble.

Conversely, a long tail of small degradations, a service that is a little slow, a little flaky, a little wrong, can quietly deplete the same amount of budget over two weeks with no single incident that triggers alarm. That slow bleed is often harder to notice and harder to attribute than a loud, obvious outage. This is part of why instrumenting budget consumption matters: you want to see both the fast burns and the slow leaks. (Burn rate alerting, which catches exactly these patterns, is the subject of rung 8.)

The mindset shift is: stop treating every incident as equally catastrophic based on how it felt. Start asking only two questions: how much did that cost, and how much is left?

What counts toward the budget.

This seems obvious but trips people up: only bad events against the SLI measurement count. Your SLI is a specific measurement of a specific thing. If your SLI measures checkout request success rate at the API gateway, then:
A downstream internal microservice being unhealthy counts only if it caused the gateway to return errors to users.
Planned maintenance windows may or may not count, depending on whether you exclude them from the valid events denominator. (Your SLI definition should make this explicit, see rung 3.)
Retried requests that eventually succeed may or may not count, depending on whether your measurement captures the first attempt or the final result.

The definition of what counts lives in the SLI spec, not in ad hoc judgment calls during an incident. If you have not written a precise SLI spec, you cannot have a precise error budget. The two are inseparable.

The workflow (copy this).

Follow these steps to go from an SLO target to a living, watchable error budget.

Step 1: State your SLO target and window.
Write down the exact number and the exact window. Example: "99.5% of checkout API requests return a 2xx response, measured over a 28 day rolling window."

Step 2: Compute the allowed failure rate.
Subtract the SLO target from 100%. Example: 100% minus 99.5% = 0.5% allowed failure rate.

Step 3: Compute the budget as a bad event count.
Estimate or measure your request volume over the window. Multiply by the allowed failure rate. Example: 5,000,000 requests times 0.5% = 25,000 allowed bad events.

Step 4: Compute the budget as equivalent downtime.
Calculate the total minutes in the window. Multiply by the allowed failure rate. Example: 28 days times 1,440 minutes/day = 40,320 minutes. Times 0.5% = 201.6 minutes.

Step 5: Identify where budget consumption is measured.
Confirm that your monitoring infrastructure actually counts SLI bad events. If you cannot query "how many bad events have occurred in the last 28 days?", you cannot watch the budget deplete. This is the instrumentation gap that makes budgets abstract rather than real.

Step 6: Note current consumption and remaining budget.
Pull the actual count of bad events in the current window. Subtract from your allowed count. State a percentage remaining. Example: "9,700 bad events consumed of 25,000 allowed. 15,300 remaining, 61.2% of budget intact."

Step 7: Write one paragraph on what you would do with full budget versus near exhausted budget.
Name a specific risky action, a schema migration, a capacity test, a live experiment, and describe how your decision changes at each end of the spectrum. This makes the "permission" nature of the budget concrete and personal.

Produce the artifact.

Produce this for one real or realistic SLO. Fill in the blanks.

Example filled in risk paragraph:
With more than 80% of budget remaining, I would proceed with the planned live migration of the orders table to the new schema, even though the migration script has only been tested in staging and carries a real risk of five to ten minutes of elevated error rates. That would cost roughly 3,000, 6,000 bad events, between 12% and 24% of the remaining budget, which is a reasonable price for shipping a change we have been deferring for six weeks. With under 10% of budget remaining, I would not touch the orders table at all this window. The migration would wait. The risk of burning the remaining budget and breaching the SLO, and the SLA penalties that follow, outweigh the urgency of the schema change. I would spend that low budget time instead fixing the flaky health check that has been contributing to sporadic bad events.

Pitfalls.

Pitfall 1: Treating any budget burn as failure

The tell: engineers apologize for "using budget" as though spending the budget is itself a mistake. The team becomes so protective of the budget that they never ship anything risky, and the budget ends every window almost untouched.

Fix: Restate the point explicitly and often, the budget exists to be spent. If you end a window with 98% of your budget unspent, you were likely too conservative: you either over invested in reliability at the expense of velocity, or your SLO is set so loosely that it imposes no real discipline. Spending budget on a risky but worthwhile action is the whole point of having it.

Pitfall 2: Never computing the budget so it stays abstract

The tell: the team knows their SLO percentage but cannot tell you how many bad events they are allowed per month. The budget is a concept they endorse in meetings but cannot look up on a dashboard.

Fix: Do the arithmetic (steps 2, 4 in the workflow above) and put the numbers somewhere visible. The budget needs to be a real countable thing, not a ratio people vaguely nod at. A Slack message once a week with "budget remaining: 14,200 of 25,000 (56.8%)" is worth more than any amount of dashboard sophistication you haven't built yet.

Pitfall 3: Ignoring burn rate until the budget is gone

The tell: the team only checks budget status when someone asks, typically during or after an incident. The budget drains steadily and nobody notices until it is nearly exhausted, at which point the window is almost over anyway.

Fix: Instrument consumption actively. Look at the rate of depletion, not just the remaining balance. If you are burning budget twice as fast as the window would suggest is normal, that is a signal worth acting on before you are in the red. (Burn rate alerting, the subject of rung 8, automates this.)

Pitfall 4: Hoarding budget and shipping nothing

The tell: the team sees a low budget warning and freezes everything for the rest of the window, including innocuous bug fixes and low risk deploys that are extremely unlikely to affect the SLI. The budget becomes an excuse for paralysis rather than a precision risk signal.

Fix: Apply the freeze selectively. A low error budget should freeze changes that touch the code paths your SLI measures, especially anything with a known history of causing bad events. It should not freeze unrelated backend work, documentation, or changes to systems that do not affect your measured SLI. The goal is to protect the budget from likely costs, not to punish the team with general inactivity.

Pitfall 5: Counting the wrong events into the budget

The tell: your "bad event count" includes errors from planned maintenance windows, synthetic monitoring probes, or retries that eventually succeeded, things that arguably do not represent a user experiencing a failure.

Fix: Audit what your SLI actually measures and make sure your budget consumption metric matches precisely. Bad events for budget purposes are exactly the events that count as "bad" in your SLI numerator definition. If planned maintenance is excluded from valid events in your SLI, those errors do not count against the budget either. Precision here matters because sloppy counting erodes trust in the budget as a number.

Pitfall 6: Confusing budget exhaustion with SLA breach

The tell: someone says "we're about to breach our SLA" when they mean "we're about to exhaust the error budget." Or, the budget is treated as identical to the SLA threshold, any burn at all is treated as a contractual violation.

Fix: Keep the three concepts distinct. The SLI is the measurement. The SLO is your internal target. The SLA is a separate, lower set contract with external parties. Exhausting the error budget means you have hit your SLO target, which may or may not trigger SLA consequences depending on how the SLA is written. Many SLAs have their own measurement periods, grace clauses, and credit formulas that are deliberately offset from the SLO. Treat SLO breach as an internal quality signal; treat SLA breach as a separate legal and business event.

Terms used.
Reliability: The property of a system that describes how consistently it does what users expect. In this lesson, reliability is always quantitative, a ratio of good interactions to total interactions.
Service Level Indicator (SLI): A quantitative measurement of one aspect of the service's behavior from the user's perspective. The SLI produces the ratio that the SLO target is applied to.
Service Level Objective (SLO): The internal target for the SLI. An SLO of 99.5% means you aim to keep the SLI at or above 99.5% over the specified window. It is a chosen target, not a contractual commitment.
Service Level Agreement (SLA): A contract with customers or users that includes reliability commitments and consequences for breach. The SLA target is typically set below the SLO to provide a buffer.
Good events: Requests or interactions that the SLI definition counts as successful. The numerator of the SLI ratio.
Valid events: All requests or interactions that the SLI definition counts as eligible measurements. The denominator of the SLI ratio.
Allowed failure: The fraction of valid events that are permitted to be bad without breaching the SLO. Equal to 100% minus the SLO target.
Error budget: The total count (or equivalent duration) of allowed bad events within a given measurement window. Computed as: allowed failure rate times total valid events (or total window minutes).
Budget consumption: The number of bad events that have already occurred in the current window. The amount of the error budget that has been spent.
Budget remaining: The error budget minus consumed bad events. The amount of allowed failure still available. When this reaches zero, the SLO is breached for the window.
Velocity vs reliability tradeoff: The tension between shipping new features or changes quickly (which risks introducing failures) and maintaining stable, reliable service. The error budget converts this from a values argument into a quantified accounting decision.
Measurement window: The time period over which the SLI is computed and the budget is denominated. Common choices are 28 day rolling, 30 day rolling, or calendar month.
Rolling window: A measurement window that slides forward continuously, always covering the most recent N days, rather than resetting at a fixed calendar boundary.
SLO target: The specific percentage chosen as the reliability goal for a given SLI. The SLO target determines the allowed failure rate and thus the size of the error budget.
Number of nines: A shorthand for expressing reliability targets (99.9% = "three nines," 99.99% = "four nines"). More nines means a smaller error budget and tighter constraints on the team.
Burn rate: How fast the error budget is being consumed relative to the rate at which the window is elapsing. A burn rate greater than 1 means you are spending budget faster than the window replenishes, putting you on a trajectory to exhaust it.
Error budget policy: A pre written set of rules that specifies what the team does at each budget tier (healthy, low, exhausted). Covered in rung 6. A budget without a policy attached is information without action.

Going deeper.

Read:
The original public framing of error budgets comes from Google's Site Reliability Engineering book (freely available online). Chapter 3 covers the SLO/error budget philosophy at length. Read it not for specific tooling details but for the philosophical arguments about why treating reliability as a budget changes organizational behavior.

Practice:
Pick a service you operate or know well. Estimate its request volume over a month. Set a hypothetical SLO (or use the real one if it exists). Produce both computations from the artifact template, bad event count and equivalent downtime. Then write the risk paragraph. The exercise of naming a specific risky action and explaining how the budget balance changes the decision is the fastest way to internalize what the budget actually governs.

For the instrumentation side: look at whatever monitoring tool your team uses and find a way to query the count of SLI bad events over the last 28 days. If you cannot find it, that is your first reliability project, without this number, your budget is conceptual, not operational.

Bridge to rung 6:
You now understand what an error budget is, how to compute it, and why remaining budget is permission to take risk. But a budget without a policy is just a number. Left to interpretation, the same budget balance will mean "freeze everything" to one engineer and "ship aggressively" to another. Rung 6 covers error budget policy: the pre agreed, tiered ruleset, healthy, low, exhausted, that specifies exactly what the team does at each level. A policy turns the budget from an interesting metric into something that actually governs team behavior. It is the difference between accounting and accountability.


Part 10. Error Budget Policy.

L06, Error Budget Policy: Making the Budget Have Teeth.
A budget nobody acts on is a decoration: the error budget policy is the short, pre signed document that turns the number into a governance mechanism, healthy means ship freely, low means slow down and review, exhausted means freeze features until reliability is restored.

Tier: Intermediate Lesson handle: A one page tiered error budget policy with healthy/low/exhausted thresholds and actions, a named enforcing owner, an emergency escape hatch, and the sentence that gets product to pre sign it.

Intuition.

Picture the last time your city ran a fire drill. Nobody invented the evacuation route while the smoke alarm was going off. Somebody, weeks earlier, with coffee in hand and zero adrenaline, walked the corridors, drew arrows on a map, decided which stairwell to use and which to avoid, taped a laminated sheet to every door, and got the building manager to initial it. When the alarm sounded, nobody deliberated. They followed the sheet.

The error budget policy is that laminated sheet for your reliability budget.

You already know from Rung 5 that the SLO produces an error budget, a finite pool of allowed failure measured over a rolling window. You know the budget converts the SLO from a passive measurement into a permission system: while budget remains, you have permission to take risk; when it runs out, you do not. That's a beautiful idea. But ideas don't stop deploys. Agreements do.

Here is what happens in organizations that track the error budget but never write the policy. The budget is at thirty percent remaining, clearly stressed. A product manager walks in on Monday with a launch that has been on the roadmap for two months, and the launch absolutely must happen on Thursday. The on call engineer knows this is a bad idea. The product manager knows the budget exists but also knows the company is counting on that launch. Both people are smart, both are acting in good faith, and they are about to have an argument where the loudest voice or the highest title wins. The budget number is displayed on a dashboard in the background. Nobody is actually using it to govern the decision. It is theater.

Now imagine the same Monday, same thirty percent, same two people, but now there is a laminated sheet on the metaphorical wall. It says: "Below thirty three percent remaining: risky changes require explicit SRE sign off and a rollback plan verified before merge." That conversation is completely different. Neither person invented that rule in the heat of the moment. They both agreed to it three months ago in a planning meeting when the budget was full and nobody had skin in the game. The engineer isn't being obstinate. The product manager isn't being reckless. They are both just following the sheet they both signed.

That is the entire lesson. The rest is detail.

What's actually happening.

Why "pre agreed" is the only kind that works.

Human beings are terrible at negotiating rules in the middle of a crisis. Every cognitive bias we carry, loss aversion, sunk cost thinking, social pressure, the desire to not disappoint someone who is visibly stressed, conspires to override our cooler judgment. A launch that has cost six engineer months of work is on the line. The error budget is at eight percent remaining. A reasonable sounding voice says "we'll monitor it closely and roll back immediately if anything goes wrong." That sounds prudent in the moment. It usually isn't: the rollback plan wasn't verified, the monitoring coverage isn't adequate, and "monitor closely" means different things to different people.

The policy short circuits this. It was written when the budget was at one hundred percent and the stakes were theoretical. Both engineering and product were able to negotiate the thresholds fairly, because neither side had a live launch hanging in the balance. The policy that emerges from that calm conversation reflects everyone's actual values. The policy negotiated at eleven PM before a launch reflects whoever had more political capital that night.

This is not a cynical observation, it's a structural one. The policy's power comes entirely from being pre agreed. A policy written during the incident is not a policy; it is a capitulation dressed up in policy language.

The three tiers: what changes at each threshold.

Most effective policies use three tiers named by their relationship to the budget, not by arbitrary numbers. "Healthy," "low," and "exhausted" communicate meaning faster than "tier one, tier two, tier three," and the names survive translation across teams.

Healthy means a meaningful fraction of the budget remains, commonly somewhere in the top half, though the exact threshold is a team decision anchored to your window length and deployment frequency. In this tier, normal engineering velocity applies. Features ship, experiments run, risky deploys are accepted with normal review. The point of the healthy tier is to give an explicit green light, not just an absence of red. Teams that only define restrictions end up treating the budget like a trip wire rather than a governance tool.

Low means the budget has been meaningfully consumed but the SLO has not yet been breached. The budget has real work left to do, but the runway is narrowing. In this tier, the response is not a freeze, it is friction. Risky changes (large schema migrations, sweeping dependency upgrades, new features with significant surface area, anything that has caused incidents in the past) get additional scrutiny: a mandatory SRE review, a verified rollback plan, a communication plan for if the change degrades. Reliability work gets bumped up in priority, the team should be investigating why the budget was consumed this fast and addressing root causes. The low tier is the conversation, not the confrontation.

Exhausted means the SLO has been breached, or is imminent, depending on how you define your threshold. The error budget is gone. There is no more mathematical permission to take reliability risk. In this tier, the policy calls for a feature freeze: no new features, no risky changes, all engineering effort focused on reliability until the budget recovers to the low threshold. This is the tier that makes engineers nervous about product pushback, and it is the tier that makes the pre sign off essential. Product signed the policy knowing that a freeze is the consequence of exhaustion. That signature is the reason the engineer can say "we agreed to this" rather than "I'm blocking your launch."

The budget is in exactly one tier at a time, and only the named owner's declaration, not the number alone, moves it out of Exhausted.

How the tiers dissolve the dev versus ops conflict.

The classic dysfunction goes like this: developers want to ship, operators want stability, and the two groups are structurally at odds. Every deployment decision becomes a negotiation between those interests, with no neutral arbiter. The error budget policy introduces a neutral arbiter: the number.

"Should we ship this?" becomes "what does the policy say at this budget level?" That is a completely different conversation. It doesn't require either side to back down from a position, it requires both sides to look at a third thing they both agreed describes reality. The developer who is frustrated by a freeze isn't being told their work is bad; they're being told the shared number that both teams agreed governs deployments says the budget is exhausted. The operator who wants to slow down isn't exercising veto power over product decisions; they're reporting that the shared number crossed the threshold that both teams agreed triggers the freeze.

This only works if both engineering and product signed the policy. An engineering only policy is a wish. A policy signed by product has organizational weight.

Thresholds: anchored to measurement, not intuition.

A common mistake is picking round number thresholds with no relationship to historical data. "We freeze when we've used fifty percent of the budget" sounds reasonable until you realize your deployment cadence is fast enough that you routinely use forty five percent in a week of normal operations, meaning you'd trigger the low tier almost constantly even during stable periods.

Effective thresholds are anchored to measurement: look at historical budget consumption during periods you considered good reliability months, and set the healthy to low threshold at a point that rarely triggers during those periods. Look at periods you considered bad, and confirm the thresholds would have triggered then. The exact percentages are less important than being calibrated to your actual system behavior.

Whatever thresholds you choose, define them precisely in the policy. "We've used a lot of budget" is not a threshold. "Budget remaining falls below thirty three percent" is a threshold. If two people reading the policy could disagree about whether a threshold has been crossed, the threshold is underspecified.

The escape hatch: keeping the policy from becoming a roadblock.

A feature freeze that prevents a critical security patch from shipping is not a reliability policy, it's a liability. Every error budget policy needs an explicit escape hatch defining the narrow category of changes that ship regardless of tier.

The escape hatch is not "important things." Every launch looks important to someone. The escape hatch covers two categories:

Security fixes where the vulnerability poses live risk to users or data, and leaving it unpatched is more dangerous than shipping during a freeze. The decision to invoke the escape hatch for a security fix is not optional, it is what any reasonable engineer would do and the policy should acknowledge it rather than leave it as an awkward exception.

Genuine operational emergencies where the alternative to shipping is service loss worse than the current state. This includes emergency rollbacks, hotfixes for outages already in progress, and changes that are required to keep the service from total failure.

The escape hatch is emphatically not for "we really want to ship this feature" or "the stakeholders are counting on this" or "we already announced this to customers." If the policy allows those exceptions, it is not a policy, it is a suggestion box.

Write the escape hatch into the policy explicitly: "The following categories of change are exempt from the feature freeze: (a) security fixes addressing active vulnerabilities; (b) emergency mitigations for in progress outages. Invoking the escape hatch requires the policy owner to be notified within one hour."

The named owner: the policy needs a human, not a process.

A policy enforced by nobody is theater. There must be one named role, not a team, not a committee, a role with a specific on call person filling it at any given time, that has both the responsibility and the organizational authority to call a freeze and hold it.

In many organizations this is a staff or principal SRE, the engineering manager of the service, or the tech lead. The specific title matters less than two things: the person has organizational standing to say "we are in a freeze" and have it stick, and the person is reachable. An owner who is traveling internationally for two weeks during which the budget is exhausted and nobody can invoke the freeze is not a policy, it is a governance gap.

The policy should name the role (not the individual, people change roles) and how to reach the current person in that role. "The service's on call SRE lead is the policy owner; reach them via the on call rotation channel." If the owner is unreachable, the policy should specify a backup.

The exit criteria: how you get out of a freeze.

A freeze with no exit criteria is a trap. Teams that have been frozen for unclear reasons lose morale, lose trust in the policy, and eventually start working around it. The policy must specify what "back in the black" means: what budget level must be recovered before the freeze lifts, and over what window that recovery is measured.

The exit criterion is usually returning to the low tier threshold: the freeze triggered at exhaustion, and it lifts when the budget recovers to the low threshold. This means the exit is symmetric with the entry, you enter the low tier on the way down, exit the freeze on the way up. That symmetry makes the policy easier to reason about and harder to game.

The exit also requires the owner to make an explicit call that the freeze is lifted. The budget recovering doesn't automatically resume normal velocity, the owner reviews the situation, confirms the root causes of the budget burn have been addressed or at least identified, and then announces the lift. Automatic exits create the impression that the budget managing itself is good enough, which undermines the policy's governance function.

The workflow (copy this).
Pull your historical data. Before writing a single word of policy, look at twelve months of error budget consumption. Identify which months were operationally healthy, which were stressful, and which involved significant outages. You want thresholds that would have been quiet during healthy months and loud during bad ones.
Draft the three tiers with provisional thresholds. Start with: healthy (above X%), low (Y% to X%), exhausted (below Y%). Calibrate X and Y using the historical data from step 1. Write one sentence for each tier describing the observable condition and two to four sentences describing what changes under that tier.
Define the escape hatch categories explicitly. Write the specific, narrow list of change types that are exempt from the freeze tier. Resist the urge to add "other critical changes at the owner's discretion", that clause will swallow the policy.
Name the policy owner role and the backup. Identify the role by title and specify how to reach the current occupant. Name the backup in case the primary is unavailable. Write this directly into the policy document.
Write the exit criteria. Specify the budget level that lifts the freeze, the measurement window used to verify recovery, and the requirement for an explicit owner declaration.
Get pre sign off from engineering and product. Schedule a thirty minute review with the engineering lead and product owner. Walk through the thresholds with historical context. The goal is a signed acknowledgment from both parties that the policy governs deployment decisions. Get this in writing, a comment in a shared doc, a Slack acknowledgment in a durable channel, an email. Oral agreements are invisible six months later.
Publish the policy visibly. Put it in your team wiki, link it from your service's runbook, and link it from the dashboard where the error budget is displayed. The policy must be findable at 2 AM without knowing where to look.
Review annually or after any incident where you felt the policy failed you. Thresholds calibrated to last year's deployment cadence may be wrong this year. The policy is a living document, not a contract carved in stone.

Produce the artifact.

The one page error budget policy. Copy this template and fill in the bracketed sections:

Pitfalls.

Pitfall 1: No policy at all, "we use judgment"
The tell: every deployment decision involving reliability is a negotiation. Engineers feel like they're always fighting the same battle. Launches that "everyone knew were risky" keep happening anyway.
Fix: draft the policy in the next planning meeting. Use the template above with placeholder thresholds. Even a rough first version is infinitely better than no version, it gives both sides something to edit rather than something to invent from scratch mid incident.

Pitfall 2: Policy exists but product never signed it
The tell: the policy is in the engineering wiki. The product manager has never seen it. The first time the freeze is invoked, it feels to product like a unilateral engineering veto.
Fix: the sign off step is not optional. If product won't sign, you don't have a policy, you have an engineering preference dressed up as a policy. If you can't get sign off, escalate: the inability to agree on the policy during a calm planning meeting predicts a worse conversation during an incident.

Pitfall 3: Negotiating thresholds during the incident
The tell: the error budget is visibly depleted, a launch is planned for tomorrow, and someone says "let's look at the policy and see if we should adjust the thresholds given the circumstances."
Fix: treat the policy as frozen during incidents and launches. Any threshold adjustments happen during the next scheduled review, not while the budget is under pressure. Write this explicitly into the policy: "Thresholds are not adjusted mid window except through the full review process."

Pitfall 4: No named owner, so nobody enforces it
The tell: the freeze threshold is crossed. Everyone can see it on the dashboard. Deploys continue. Somebody assumed someone else would call the freeze.
Fix: the owner role must be a single role with a current occupant, not "the team" or "engineering leadership in general." If your organization has an on call rotation, the primary on call SRE or the SRE manager is a natural owner. Put the name (of the role, not the person) in the policy document alongside the contact method.

Pitfall 5: No escape hatch, so the policy creates a security problem
The tell: a critical vulnerability is disclosed. The budget is at zero percent. Someone discovers that the policy, as written, prevents shipping the patch. Engineering and legal are now having a tense conversation while a known vulnerability is live.
Fix: write the escape hatch before you need it. The two categories, live security vulnerabilities and in progress outage mitigations, are narrow enough that they don't undermine the policy but broad enough to cover the cases where the policy would otherwise cause harm.

Pitfall 6: Thresholds so loose the freeze never triggers
The tell: the "exhausted" threshold is set at zero percent remaining. The policy technically calls for a freeze only when every single allowed failure event has been spent. In practice, the budget is regularly at two percent for weeks at a time with no tier change.
Fix: calibrate thresholds using historical data as described in the workflow. If the freeze has never triggered in twelve months despite periods of clear reliability stress, the thresholds are set wrong. A policy that never activates provides no governance.

Pitfall 7: Freeze with no exit criteria, so the team stays frozen indefinitely
The tell: the freeze was called three weeks ago. The budget has been recovering for ten days. Nobody has officially lifted it. Engineers are starting to do shadow deploys to work around the freeze. Morale is visibly declining.
Fix: write explicit exit criteria including both the budget recovery threshold and the owner's explicit declaration. When the criteria are met, the owner should proactively declare the lift with a brief written note to stakeholders. Make the lift a small ceremony, it signals that the system is working and acknowledges the team's reliability work.

Terms used.
Error budget: The complement of the SLO target expressed as allowed failure, the finite pool of unreliability the service is permitted to exhibit over the measurement window before the SLO is breached.
Budget consumption: The portion of the error budget spent so far in the current measurement window, expressed as a fraction of the total allowed failure or as a percentage of budget used.
Budget remaining: The error budget not yet consumed, total allowed failure minus failure that has already occurred. When this reaches zero, the SLO has been breached.
Error budget policy: A short, pre agreed written document defining what engineering and product teams will do as a function of how much error budget remains. Establishes tiers, thresholds, actions, owner, and escape hatch.
Budget tier (healthy/low/exhausted): One of the named threshold bands in the error budget policy. Healthy indicates normal velocity; low indicates heightened review and reliability focus; exhausted indicates a feature freeze.
Feature freeze: The state triggered when the error budget is exhausted, during which no new features or risky changes ship and all engineering effort is redirected to reliability recovery.
Escape hatch: An explicit, narrow provision in the error budget policy naming the categories of change (typically security fixes and in progress outage mitigations) that are exempt from the feature freeze.
Policy owner: The named role (and its current occupant) who has organizational authority to declare a freeze, lift a freeze, and enforce the policy's provisions. Must be a single role, not a committee.
Dev versus ops conflict: The structural tension between development teams (incentivized toward shipping velocity) and operations teams (incentivized toward stability), which the error budget policy resolves by replacing opinion with shared measurement.
Velocity vs reliability tradeoff: The fundamental tension between the rate at which software is changed and deployed and the stability and predictability of the resulting system. The error budget quantifies how much of this tradeoff the team is allowed to make in a given window.
SLO (Service Level Objective): The internally set reliability target for a service, the percentage of good events the service aims to deliver over a defined measurement window. The source from which the error budget is derived.
Rolling window: A measurement window that moves forward continuously in time, always spanning the most recent N days, rather than resetting at calendar boundaries.
Reliability program: The broader organizational practice of setting SLOs, tracking SLIs, maintaining error budget policies, alerting, on call, and postmortems, the full suite of practices that make reliability a managed property rather than an emergent one.

Going deeper.

Read: The SRE Workbook (Google, free online) dedicates a chapter to error budget policies and includes real policy templates that various Google teams have used. The chapter called "Implementing SLOs" covers the negotiation dynamics in more depth than this lesson can.

Practice: Run a tabletop exercise with your team. Present three historical scenarios, one where the budget was healthy, one where it was low, one where it was exhausted, and ask everyone to write down independently what they would have done. Compare answers. If they diverge, you have calibration work to do before you need the policy to actually work.

Practice: Take your current deployment calendar for the last quarter and retroactively apply your draft policy thresholds to it. How many times would the freeze have triggered? How many times would it have triggered and you would have overridden it anyway? That override count tells you either that your thresholds are too tight or that you have cultural work to do before the policy has real teeth.

Bridge to Rung 7: The policy tells you what the team does as the budget depletes. But it doesn't tell you when to wake a human up at 3 AM. Rung 7 answers that question: it establishes that pages should fire on user facing symptoms, not on causes, and introduces the four part test (urgent, actionable, requiring judgment, high impact) that distinguishes a true page from a log line masquerading as one. With budget and policy in place, you now have the governance framework that alerts will feed into, which makes understanding why and how to alert on symptoms all the more important.


Part 11. Symptoms Not Causes.

Alerting on Symptoms, Not Causes.
The smoke alarm principle: page humans when users are hurting, not when a machine metric looks interesting.

Tier: Advanced Lesson handle: A classified audit of at least six alerts (symptom vs. cause) with a keep/demote/delete decision per alert, justified against the four page properties.

Intuition.

Picture a house at 2 a.m. There is a smoke alarm on the ceiling of the hallway, wired directly to a siren that wakes everyone. There is also a small thermometer zip tied to the back of the refrigerator compressor, a thermocouple glued to the dishwasher motor, and a thermal probe stuck to the back of the oven. These four sensors are quietly logging to a notebook on the kitchen counter.

When a fire starts, the smoke alarm screams. You wake up, get everyone out, call the fire department. That is the right response. After the fire is out, or after a false alarm, you flip through the notebook. The oven probe spiked thirty minutes before the smoke alarm. That tells you something useful about cause. But you would never wire the oven probe to the siren directly. A hot oven is normal. Most of the time, a hot oven is dinner. Wiring every thermal probe to the siren means the siren goes off twelve times a night, every time the fridge compressor cycles, every time the dishwasher runs its heated dry. After a week of that, nobody gets out of bed anymore when the siren sounds. One night the siren means a real fire. Nobody moves.

This is the exact failure mode that kills on call rotations.

The smoke alarm is a symptom based alert: something is affecting the user right now. The thermal probes are cause based signals: internal machine behavior, useful for diagnosis, dangerous as wake up sirens. The principle for SLO based alerting follows directly: page on symptoms, diagnose with causes. The rest of this lesson is unpacking what that means in practice and giving you the tools to audit every alert you own.

What's actually happening.

The symptom versus cause line.

A symptom based alert fires when the user's experience has already deteriorated, or is deteriorating fast enough that you must act now to prevent it getting worse. It answers the question: Is the user hurting? The canonical examples are:
Your availability SLI drops below a threshold derived from your SLO (more requests are failing than your budget allows at this rate).
Your latency SLI shows p99 response time climbing past a threshold users actually feel.
Your checkout flow is returning errors for a detectable fraction of sessions.

Notice what all three have in common: they are measured at the user's vantage point, or as close to it as you can get. They are framed in the language of the SLI, good events over valid events, percentiles over means, the thing users asked you to do rather than the machinery you used to do it.

A symptom alert wired directly to the SLI, in the alerting config, looks like this:

A cause based alert fires when an internal resource or component crosses some threshold. It answers the question: Is something inside the system running hot? Examples:
CPU utilization on a web server fleet exceeds 85%.
A message queue depth climbs above ten thousand items.
A database connection pool is 90% exhausted.
Disk on a log host is 80% full.

These are all real signals. They are worth monitoring. They belong on a dashboard and they may eventually feed into automated remediation. But they are terrible reasons to page a human being at 3 a.m., for a reason that becomes obvious once you think it through: the vast majority of the time, any one of these conditions resolves itself without user impact. The CPU spike lasts forty seconds and subsides. The queue backs up during a batch job and drains. The disk fills because of a log rotation hiccup that self corrects. If you page on every one of these, you are paging on events that require no human action most of the time. Your on call engineer learns, correctly, given the data, that these pages are usually noise.

The catastrophic failure mode is not that cause based alerts waste time. It is that they consume attention budget. After a few weeks of cause alert noise, your on call engineer has been trained, by repeated negative reinforcement, to treat all pages as probably noise. The one page that is a real latency regression affecting 8% of your users gets the same half asleep swipe to dismiss as the forty seventh CPU spike of the month. You have not just failed to fix the problem; you have actively broken your ability to respond to it.

The four properties every page must satisfy.

A useful rubric for deciding whether an alert belongs on the paging tier has four parts. Call them the four page properties. Every alert you own should pass all four before it earns the right to interrupt a human.

1. Urgent. The situation requires action right now, not in an hour, not in the next business day, not in next sprint's backlog. If the condition could wait until the morning standup without material additional user harm, it should go into a ticket queue, not a pager queue. Urgency is about time to harm, not time to notice.

2. Actionable. There is something a specific human can do about it in the next few minutes. Not "investigate further" in the abstract, a concrete step. Restart this service. Shift traffic to this region. Roll back this deploy. If the honest answer to "what does the responder do when this fires?" is "look at it and see," the alert is not actionable; it is a notification. Notifications belong in dashboards or Slack channels, not pagers.

3. Requires human judgment. If the correct response to an alert is always the same mechanical sequence of steps, and those steps are safe to execute without a human deciding anything, then the right answer is to automate the response, not to wake a person up. Auto scaling a fleet in response to elevated load is automation. Waking someone to manually trigger an autoscale is wasted human time. The reason to interrupt a human is that the situation has enough novelty, ambiguity, or blast radius that a machine should not act unilaterally.

4. Reflects real user impact. The condition the alert describes is one that users experience as degraded service. Not a condition that might, through a chain of three more failure modes, eventually reach users. Not a leading indicator that correlates with past incidents but whose current firing might be coincidental. The connection from the alert condition to user harm must be direct and present, not theoretical and future.

Map any alert you own against these four. An alert that fails on urgency belongs in a ticket. An alert that fails on actionability belongs in a dashboard. An alert that fails on requiring human judgment belongs in an automation runbook. An alert that fails on user impact belongs nowhere near a pager.

The triage procedure the audit workflow below walks you through, one alert at a time.

Alert fatigue as an active destroyer.

Alert fatigue gets talked about as if it is a morale problem, the on call engineer is tired and grumpy. That framing undersells the damage. Alert fatigue is a reliability program failure because it degrades the detection mechanism itself.

Consider what happens when on call engineers receive fifteen pages a night, eight of which turn out to be cause based noise that required no action. Within a few weeks, the engineers adapt. They check the page, see the familiar signature of a cause alert, and dismiss it. They develop pattern recognition for "probably noise." That pattern recognition is built from the statistics of their experience: most pages are noise, therefore the prior probability that any given page is noise is high. When a genuinely bad symptom alert fires, it arrives into a mental model where pages are presumed guilty until proven innocent. The response is slower, less focused, and more likely to be aborted before the problem is diagnosed.

A noisy alert set does not merely add overhead. It trains responders to be worse at responding. This is why the audit discipline, demote, merge, delete until every page earns its interruption, is not a nice to have cleanup task. It is active maintenance of your incident response capability.

There is a related but distinct failure mode: the alert that is technically symptom based but fires so often due to a poorly chosen threshold that it becomes background noise. An availability alert that fires for five minute windows at 4 a.m. every time a batch job runs, every single night, is nominally a symptom alert, requests are failing, but it has been stripped of urgency and actionability by its regularity and its predictable, harmless nature. The fix is not to ignore it; the fix is to either exclude the batch job from the SLI's valid events window, tighten the threshold so it only fires when the failure rate is anomalous, or acknowledge the batch job window as expected behavior in the SLO's terms. The point is that a noisy symptom alert is still noisy and still needs to be fixed.

What to do with cause based signals instead.

Cause based signals are not garbage. They are essential diagnostic material. The right architecture is:
Dashboards: Cause based metrics live on dashboards organized by system layer. When a symptom alert fires and an engineer starts investigating, they pull up the dashboard and the cause metrics show them why the symptom manifested.
Tickets: If a cause metric indicates a condition that will eventually become a user facing problem, disk trending toward full over the next two weeks, a queue whose p99 drain time is growing, create a ticket. A human should fix it before it becomes urgent. But not at 3 a.m.
Automated remediation: If a cause condition reliably maps to a safe mechanical response, automate the response. The alert fires, a bot acts, a log entry is written, a human reviews it in the morning.

The on call engineer does not need to be paged when disk is at 80%. They need to be paged when the service returns errors because the disk hit 100%. The first event is a ticket. The second event is a symptom page.

The audit workflow in detail.

Cleaning up an alert set is a structured exercise, not a feelings driven purge. The audit has a clear sequence.

Step one: Inventory. List every alert configured for the service. Include alert name, the metric or expression it fires on, the current threshold, and the current routing (pager vs. chat vs. ticket).

Step two: Classify. For each alert, label it symptom or cause. The classification question is: "Does this alert fire because a user's request just failed or became slow, or does it fire because an internal resource crossed a threshold?" When in doubt, ask whether you could describe the alert condition in terms of your SLI specification. If yes, it is probably a symptom alert. If the alert condition requires knowing internal implementation details to interpret, it is probably a cause alert.

Step three: Apply the four properties. For each alert currently routed to the pager, test it against urgent, actionable, requires judgment, and user impact. Write down which properties it fails, if any.

Step four: Decide. For each alert, make one of three decisions:
Keep: Routes to pager, passes all four properties, correctly classified as symptom based.
Demote: Routes to dashboard, ticket queue, or chat notification instead of pager. Appropriate for cause based alerts and symptom alerts that fail urgency or actionability.
Delete: The alert provides no diagnostic value beyond what is captured by other alerts, or it fires on conditions that are reliably harmless. Remove it entirely.

Step five: Consolidate. After individual decisions, look for duplicate alerts, multiple alerts that fire for the same underlying incident. Duplicate paging for a single incident multiplies noise and creates coordination overhead. Identify root symptom alerts and demote or delete the derivative cause alerts that would fire in the same incident.

Step six: Review thresholds. For the alerts you keep, verify that the threshold derives from the SLO, not from a number someone typed years ago. An alert threshold that does not connect to the SLO target is arbitrary and likely to be wrong.

The workflow (copy this).
Pull the full alert inventory. List every alert in your monitoring system for the service. Columns: alert name, metric/expression, threshold, current routing (page/chat/ticket/none).
Classify each alert: symptom or cause. Symptom = fires because user facing SLI is violated or rapidly degrading. Cause = fires because an internal resource or metric crossed a threshold. Mark each row.
For every pager routed alert, score the four properties.
U (Urgent): does this require action faster than the next business day?
A (Actionable): is there a concrete step the responder takes?
J (Judgment): does this require human decision making, not automation?
I (Impact): is user harm present and direct, not theoretical?
Mark each property pass/fail.
Assign a decision to each alert.
Keep (pager): symptom based, all four properties pass.
Demote (dashboard/ticket/chat): cause based OR fails one or more page properties.
Delete: no diagnostic value, redundant, or reliably harmless.
Identify duplicate chains. Group alerts that would co fire during the same incident. Pick the highest level symptom alert as the keeper. Demote or delete the rest.
Verify thresholds on kept alerts. Each threshold should connect to the SLO target or the error budget consumption rate. If the threshold was set arbitrarily, recalibrate or mark it for follow up.
Document the decisions. For every demoted or deleted alert, record why in a shared artifact. This prevents the next engineer from re adding them without seeing the reasoning.
Produce the classified audit artifact (see next section).
Schedule a recurring review. Alert sets drift. Services change. New alerts get added informally. Set a quarterly calendar event to re run the audit.

Produce the artifact.

The artifact for this lesson is a classified alert audit table. Below is a template. Populate it with at least six real or realistic alerts from your service. Each row must include the classification, the four property scores, and the decision with a one sentence justification.

Fill this template for your actual service. If you are in a learning context without a real service, construct six plausible alerts for a hypothetical checkout API (availability, latency, payment processor error rate, database CPU, cache hit rate, and deployment pipeline duration) and apply the same analysis.

The quality bar for the artifact is: any engineer who reads the justification column can understand why each decision was made without additional context.

Pitfalls.

Pitfall 1: Paging on every cause metric you can graph
The tell: your alert list has one to one correspondence with your dashboard panels. Every graph has an alert. Most alerts are cause based (CPU, memory, queue depths, connection counts).
Fix: Audit the full list against the four properties. For each cause based alert on the pager, ask "What user facing harm results from this condition?" If the chain requires three or more additional failure steps, the alert belongs on a dashboard, not a pager.

Pitfall 2: One alert per dashboard graph as a substitute for thinking
The tell: alerts were set up by exporting thresholds directly from dashboards during an initial monitoring setup. The engineer who set them said "I'll alert on everything and tune later." Later never happened.
Fix: Re establish that dashboards and alert lists serve different purposes. Dashboards are for diagnosis. Alert lists are for interrupting humans. They should not have the same shape.

Pitfall 3: Pages with no runbook
The tell: an alert fires, the responder reads the alert name, has no immediate idea what to do, and spends fifteen minutes searching Slack history for the last time this fired and what someone did about it.
Fix: Every kept alert must have a runbook link in the alert annotation or body. The runbook does not need to be long, even a three step checklist is better than nothing. No runbook means the alert fails actionability. Demote it until the runbook exists.

Pitfall 4: Duplicate alerts co firing for the same incident
The tell: a single deploy goes bad, and five alerts fire simultaneously, availability alert, error rate alert, latency alert, dependency timeout alert, and a cause level CPU spike. The on call engineer gets five pages in ninety seconds and wastes the first ten minutes figuring out whether these are five problems or one.
Fix: Identify alert chains that would co fire for a single incident. Keep the highest level symptom alert that is actionable. Demote the derivative alerts, they belong on the incident dashboard, not the pager. Some monitoring systems support alert grouping or inhibition rules; use them.

Pitfall 5: Thresholds disconnected from user impact
The tell: the alert threshold is a round number, "alert when error rate exceeds 1%", that nobody can trace back to an SLO target or an error budget burn rate. The threshold was set at system launch and has never been revisited.
Fix: For every kept symptom alert, answer the question: "At this threshold, how fast is this burning the error budget?" A threshold that fires at a rate that would exhaust the monthly error budget in four hours is probably calibrated correctly for urgency. A threshold that fires at a rate that would exhaust the budget in six months is almost certainly not urgent enough to page on. Recalibrate thresholds to the budget math. (Rung 8 gives you the precise framework for this.)

Pitfall 6: Keeping a noisy alert "just in case"
The tell: the team knows the alert fires too often and is usually harmless, but nobody wants to delete it because "what if it's the one time it matters?" The alert has become a security blanket.
Fix: Name the fear directly. Ask: "What user facing harm would we miss if this alert did not exist, given that we already have these other symptom alerts?" If the answer is "none", because a genuine user facing incident would trigger a symptom alert anyway, delete the cause alert. If the answer reveals a genuine coverage gap, fix the gap with a proper symptom alert rather than keeping the noisy cause alert as a proxy.

Terms used.
Symptom based alert: An alert that fires because a user facing SLI is violated or is degrading fast enough to cause imminent user harm. Measured at the user's vantage point.
Cause based alert: An alert that fires because an internal system resource or component has crossed a threshold. Measured inside the infrastructure, not at the user boundary.
Page: An interrupt level notification routed to an on call engineer's mobile device or pager, intended to require immediate action. Distinct from a chat notification or ticket.
Actionable alert: An alert for which there is a concrete, describable human action that addresses the condition. An alert is not actionable if the only response is "look at it."
Alert fatigue: The degradation of on call response quality caused by excessive alert volume, particularly from alerts that are noisy or routinely require no action. Alert fatigue trains responders to dismiss pages habitually, reducing response effectiveness.
Ticket vs. page: A ticket is a work item addressed during business hours; a page is an immediate interrupt. Cause based alerts and non urgent conditions should produce tickets. Only urgent, actionable, judgment requiring, user impacting conditions should produce pages.
Alert audit: A structured review of every alert in a service's monitoring configuration, classifying each by type (symptom vs. cause), scoring it against the four page properties, and assigning a keep/demote/delete decision.
Service Level Indicator (SLI): A quantitative measurement of some aspect of the service as experienced by users, the ratio of good events to valid events.
Service Level Objective (SLO): The target value or range for an SLI over a defined window. The SLO defines the reliability the team is committed to maintaining.
Error budget: The amount of allowed failure derived from the SLO, the complement of the SLO target. If SLO is 99.9% availability, the error budget is 0.1% of valid events over the window.
Availability SLI: An SLI measuring the fraction of requests that received a successful response.
Latency SLI: An SLI measuring the fraction of requests completed within a defined latency threshold, typically expressed at a high percentile (p99, p99.9).
Percentile (p99, p99.9): The value below which a given percentage of observations fall. p99 latency is the latency threshold that 99% of requests complete within. Percentiles capture tail behavior that averages obscure.
Measurement vantage point: The location in the system from which an SLI is measured. User side or load balancer edge measurements capture more of the user experience than measurements taken deep inside a backend.
Burn rate: How fast the error budget is being consumed relative to the rate at which it replenishes. A burn rate of 1x means the budget will be exactly exhausted at the end of the window. Higher burn rates indicate faster consumption.
On call rotation: The schedule that assigns which engineer is responsible for responding to pages at any given time, usually cycling through a team with defined handoffs.
Runbook: A document that describes what an on call engineer should do when a specific alert fires, typically a numbered checklist of investigation steps and potential mitigations.
Dashboard that answers questions: A monitoring dashboard organized around the questions an engineer asks during an incident (top down from user impact to system cause), rather than a flat collection of all available metrics.

Going deeper.

Read: Before moving to rung 8, it is worth sitting with a real monitoring system's alert configuration, even a personal project's, and running the audit workflow on it. The exercise of writing down the justification for each keep/demote/delete decision cements the symptom vs cause distinction in a way that reading about it does not.

Practice: Take a service you operate or are familiar with. List ten alerts (real or plausible). Classify them. Score the four properties. Write the audit table. Then ask: if every demoted alert were removed from the pager tomorrow, which genuine user facing incident would go undetected? If the answer is none, the demotions are correct. If you find a gap, you have just identified a missing symptom alert, write its specification using the SLI framing from rung 3.

Practice (alert de duplication): Sketch a single failure scenario, say, a database returning errors. List every alert that would fire in that scenario across your monitoring stack. Group them. Ask which single alert, if it were the only alert, would be the right one to page on. That exercise reveals how much redundant noise most alert sets carry.

Bridge to rung 8: The audit discipline in this lesson gets you to a clean set of symptom based pages, but it leaves one design question open: when should the symptom alert fire? A naive availability alert fires when the error rate crosses a fixed threshold, say, 1%. But a 1% error rate for thirty seconds is very different from a 1% error rate sustained for four hours. The first may cost almost nothing in budget terms; the second may exhaust your entire monthly allowance. Rung 8 introduces burn rate alerting on the error budget, a framework that fires alerts based on how fast the budget is being consumed, using multiple time windows simultaneously to catch both sharp spikes and slow leaks. Burn rate alerting is the natural evolution of the symptom based philosophy: instead of alerting on the symptom's magnitude alone, you alert on the symptom's pace of harm. The classified audit you built in this lesson is the prerequisite, you need a clean, symptom based alert set before layering burn rate logic on top of it.


Part 12. Burn Rate Alerting.

Burn Rate Alerting on the Error Budget.
The gauge that matters is not how full the tank is, it's how fast you're draining it: burn rate alerting replaces fixed error rate thresholds with a multiplier on budget consumption speed, and uses multiple window pairs in parallel to catch both catastrophic spikes and quiet, steady leaks.

Tier: Advanced Lesson handle: A multi window, multi burn rate alert scheme for one SLO, at least two alerts with burn rate multiplier, window(s), page/ticket routing, target failure mode, plus a written tradeoff paragraph on detection time, budget consumed, and false alarm rate.

Intuition.

Picture a road trip. You have a full tank of gas before you leave. Your car's gauge has two pieces of information: how much fuel remains, and, less obviously, how fast you're burning it. Most people drive by watching the needle drop toward empty. That works well enough when the needle moves slowly. But imagine your fuel injector springs a small leak and you're losing gas ten times faster than normal. The needle is still in the "safe" zone when you leave. It looks fine for the first hour. Then, without warning, you're stranded at the side of the highway, fifty miles short of your destination.

Now imagine your car had a second gauge: not a fuel level gauge, but a burn rate gauge. It watches how quickly the level is dropping over the last few minutes, compares that rate to the expected rate for a normal drive, and computes a multiplier. If you're burning fuel at one times the normal rate, you'll arrive with the expected amount left, no problem. If the burn rate multiplier climbs to two, you'll run out halfway through. If it climbs to ten, you'll be stranded in less than an hour. The gauge doesn't wait for the tank to hit empty. It warns you early, while you still have time to pull over, diagnose the injector, and get moving again.

That is exactly what burn rate alerting does for your error budget.

Your SLO defines a budget of allowed failures over a window, say, 0.1% of requests can fail over a rolling thirty day period. That budget translates to a finite number of allowed bad events, or equivalently, a finite fraction of the total window's time. Spending the budget at exactly 1x the normal rate means you'll exhaust it precisely when the window rolls over, by design, you've used your full allowance but no more. Spending it at 2x means you'll exhaust it in fifteen days. At 10x, three days. At 100x, less than eight hours.

A fixed error rate threshold, "page if error rate exceeds 2%", is blunt in a way that matters. It fires the same alarm whether the rate has been at 2.1% for thirty seconds (a blip, probably noise, might self heal) or has been at 2.1% for six hours (a genuine slow leak that has consumed a substantial fraction of your monthly budget). It's indifferent to urgency. Burn rate alerting is not indifferent: it asks "given how fast I'm spending the budget right now, when will it be gone?" That question anchors the alarm to actual user impact and actual operational urgency.

The final piece of the intuition is why you need more than one alert. A single fast burn alert, "if the burn rate is extremely high over the last five minutes, page immediately", catches the catastrophic bad deploy. The service is on fire, the alert fires in minutes, you page the on call engineer. But a slow, steady degradation, say, a misbehaving dependency that causes 0.3% extra errors, all day, every day, will never exceed that fast threshold. It looks fine every five minutes. Over a month, though, it drains your budget almost completely. A second alert watching a longer window at a more modest sustained burn threshold catches it. The two alerts are not redundant; they are complementary. They cover different failure shapes.

What's Actually Happening.

The Math Behind Burn Rate.

The error budget for an SLO is straightforward to compute. If your target is 99.9% availability over a thirty day rolling window, your allowed failure fraction is 0.001. Applied to the total number of requests in that window, or to the total minutes in that window if you're working with time based budgets, you get your allowed failure count.

Burn rate is defined as: how fast is budget being consumed right now, divided by the rate that would exactly exhaust the budget over the full window? A burn rate of 1 is perfectly sustainable: keep this up for the full window and you'll end at exactly zero budget remaining. A burn rate of 2 means you're spending twice as fast, keep this up and you run out in half the window's duration. A burn rate of N means you run out in (1/N) of the window.

Concretely: if your SLO window is thirty days and you currently have a burn rate of 10, the budget will be exhausted in three days at the current error rate. If the burn rate is 60, it's exhausted in twelve hours. These numbers are not magic, they fall directly out of the definition. Burn rate is not a mysterious quantity that requires vendor tooling; it's a ratio, and you can compute it from any observability system that lets you query error rate over a time range.

The important thing to hold onto: burn rate is a present tense multiplier, not a future prediction. It tells you "if things continue exactly as they are right now for this measurement window, how long until zero budget?" Things may not continue as they are, the incident may worsen, or it may self heal. The burn rate gives you urgency information, not a precise deadline.

Why Fixed Thresholds Fall Short.

A fixed threshold on error rate (or on raw error count) has a fundamental problem: it collapses two separate dimensions, how bad is the error rate, and how long has it been bad, into a single number that only captures the first dimension. As a result:
It ignores duration. A 3% error rate for thirty seconds is noise. A 3% error rate for twelve hours is a crisis. A fixed threshold treats them identically the moment the rate exceeds the line.
It ignores the SLO target. A 3% error rate against a 99% SLO target is still within budget. Against a 99.99% target it is catastrophic. The fixed threshold doesn't know which world it's in.
It fires on blips. Short lived spikes that self resolve cause pages, wake engineers at 3 a.m., and train the on call rotation to ignore alerts. This is alert fatigue, and it is one of the most dangerous failure modes in reliability engineering.
It misses slow leaks. A 0.15% error rate on a 99.9% SLO is above budget, but barely. Over a full month it exhausts the budget. A threshold set at 0.5% never fires. The leak drains quietly.

Burn rate solves the duration problem by folding the measurement window into the question it's answering. A very high burn rate over a short window is an emergency. A moderate burn rate sustained over a long window is also serious, just in a different, slower moving way.

The Three Way Tradeoff.

Every alerting system lives in a triangle of competing constraints:

Detection time is how quickly the alert fires after the incident begins. Shorter is better, you want to know fast.

Budget consumed before notification is how much of your error budget is spent before a human is paged. If the alert fires thirty minutes into a 60x burn event, you've already burned half your monthly budget while asleep. Shorter is better.

False alarm rate is how often the alert fires when there is nothing actually wrong. Higher false alarm rates cause alert fatigue, which causes engineers to tune out real alerts, which causes outages to go unresponded. Lower is better.

These three constraints pull against each other. To improve detection time, you shorten the window, but short windows are noisy, so false alarms go up. To lower false alarms, you raise the burn rate threshold, but now slow burn events never trigger, so detection time for slow events gets worse. To reduce budget consumed, you fire earlier, but early firing on incomplete evidence means more noise.

There is no configuration that optimizes all three simultaneously. Every alert scheme involves explicit tradeoffs, and those tradeoffs should be written down as part of the alert's documentation, not left implicit. "We chose a 60 minute window for the fast burn alert because our traffic is low and a 5 minute window fires on noise; we accept that budget consumption before page may be as much as 5% of the monthly budget for a 14x burn event."

Fast Burn Alerts: Catching the Bad Deploy.

The fast burn alert is designed to catch the incident that is actively destroying your service. Think: a bad deploy lands at 2 p.m., error rates jump from 0.05% to 8%, the burn rate climbs to something very high, call it 50x or more. You want a page within minutes.

A fast burn alert uses a short observation window, on the order of a few minutes to an hour, and a high burn rate threshold. The short window means you're looking at very recent data. The high threshold filters out noise: a momentary spike from a single retry storm that resolves in 90 seconds won't sustain a 50x burn rate over even a five minute window.

The failure mode a fast burn alert catches: acute, high severity incidents. A new deployment that breaks a critical code path. A downstream dependency that goes completely dark. A configuration push that flips a critical feature flag the wrong way.

What it does not catch: anything below its burn rate threshold. If the threshold is 14x and the actual burn rate is 4x, the fast burn alert never fires. This is intentional, a 4x burn rate is not an emergency (your budget lasts a week, not hours), but it means you need something else watching the slower failure shape.

Slow Burn Alerts: Catching the Quiet Leak.

The slow burn alert is designed to catch the incident that looks fine every minute but is gradually draining your budget. Think: a new library version introduced a subtle race condition that affects 0.3% of requests. No spike, no obvious anomaly. The p99 latency is fine. The error rate is at 0.3%, above your 0.1% SLO target, but barely visible in a busy dashboard. Burn rate is maybe 3x. It's been this way for four days. You've already spent 12% of your monthly budget on a bug you haven't noticed.

A slow burn alert uses a long observation window, on the order of several hours, and a lower burn rate threshold. The long window smooths out noise: a 3x burn rate sustained over six hours is a genuine signal, not a blip. The lower threshold means it can fire on moderate, sustained degradation that a fast burn alert would never catch.

The failure mode a slow burn alert catches: chronic, moderate severity degradation. Memory leaks that gradually increase error rates over hours. Dependency degradation that causes elevated timeouts at a low but sustained level. Infrastructure drift (disk filling, connection pool exhaustion slowly approaching) that slightly elevates errors for days before reaching crisis.

What it does not catch: anything shorter than its window. A thirty minute bad deploy that then rolls back will barely register on a six hour window. That's fine, the fast burn alert already caught it.

Multi Window Confirmation: Reducing False Alarms on the Fast Alert.

One sophisticated refinement is to require that both a short window and a slightly longer window agree before paging. For example: the fast burn condition requires that the burn rate over the last five minutes AND the burn rate over the last thirty minutes both exceed the threshold. This means a thirty second spike that resolves itself doesn't fire the alert, the five minute window might show the spike, but the thirty minute window will have diluted it. A real incident that starts five minutes ago and is still burning will show up on both windows.

This confirmation logic trades a small amount of detection time (you wait for the longer window to also register) against a meaningful reduction in false alarms. For services with moderate or high traffic, the tradeoff is usually worth it. For low traffic services, even the longer confirmation window may be noisy, and you may need to rely more on the slow burn alert.

The key insight: the multi window structure is not about redundancy, it's about signal quality. The short window gives you speed; the long window gives you confidence. Requiring both gives you fast response to real events and patience for noise.

A fast burn rule that requires both windows to agree, expressed against pre aggregated error ratio metrics:

Choosing Your Thresholds: Illustrative Reasoning, Not Canonical Numbers.

There is a common temptation, especially after reading reliability engineering literature, to copy specific numbers from examples and use them directly. Resist this. The right burn rate thresholds and window lengths for your service depend on:
Your SLO window length. A thirty day window gives you very different math than a seven day window. Burn rates compound differently.
Your traffic volume. Low traffic services need wider windows and higher thresholds to avoid noise; very high traffic services can use narrow windows reliably.
Your release cadence. A team that deploys hourly needs to catch bad deploys faster than a team that deploys weekly.
Your incident response capability. If your on call rotation takes thirty minutes to respond, a five minute detection window doesn't help much, and a high false alarm rate from a short window actively hurts you.
Your tolerance for budget consumption before page. A startup with a single on call engineer might accept spending more budget before waking someone up. An infrastructure team supporting hundreds of dependent services might need tighter detection.

Use the burn rate concept as a framework for reasoning about these tradeoffs, then calibrate the numbers to your actual conditions. The right approach is: start with thresholds that reflect the urgency level you want (this burn rate would exhaust the budget in X hours, is that urgent enough to page?), observe false alarm rates in practice, and tune.

The Workflow (copy this).

Step 1: Confirm your SLO parameters.
Write down: the SLO target (e.g., 99.9%), the window (e.g., 30 day rolling), and the allowed failure fraction (1 minus the target, e.g., 0.001). Also note what "bad event" means for your SLI, a failed HTTP request, a latency breach, etc.

Step 2: Compute the budget.
Express the budget in whichever unit your alerting system uses. If you're working with request counts, your budget is (allowed failure fraction no total requests in window). If you're working with time, your budget is (allowed failure fraction no total minutes in window). For a 99.9% SLO over 30 days: 0.001 no 43,200 minutes = 43.2 minutes of allowed downtime.

Step 3: Design your fast burn alert.
Ask: "What burn rate would exhaust the budget in a timeframe I consider a genuine emergency, something that warrants waking an engineer right now?" Think in terms of hours: if the budget would run out in two to four hours, that is an emergency. Compute the burn rate that corresponds to that urgency level given your window. Choose a short observation window (minutes to one hour), short enough to detect quickly, long enough to survive brief spikes. Document: burn rate threshold, observation window, what failure shape it catches, how much budget is consumed before the page fires at this threshold and window length, and the estimated false alarm rate from your traffic patterns.

Step 4: Decide whether to add multi window confirmation to the fast burn alert.
If your traffic is high enough that the short window is reliable, single window is simpler. If you have enough false alarms from noise, add a second, slightly longer window as a confirmation gate: both must breach the threshold to fire. Document the detection time cost of this choice.

Step 5: Design your slow burn alert.
Ask: "What sustained burn rate would I want to know about even if it's not an emergency right now, something I should address during business hours before it drains my budget?" Think in terms of days: a burn rate that would exhaust the budget in two to five days might warrant a ticket, not a page. Choose a long observation window (several hours) and a lower burn rate threshold. Document: burn rate threshold, observation window, target failure shape, page vs. ticket routing, and budget consumed estimate.

Step 6: Assign page vs. ticket routing.
Fast burn alerts nearly always warrant a page, they represent acute emergencies. Slow burn alerts may warrant a ticket or low urgency notification routed to a queue, escalating to a page only if the burn rate climbs further. Be explicit: "This alert creates a ticket in the reliability backlog. If the burn rate climbs above X over the short window, the fast burn alert takes over."

Step 7: Name the failure each alert catches.
Write one sentence per alert: "This alert fires when failure shape, for example, a bad deploy, a dependency outage, causes the budget to burn at N x or faster over window, and the budget would be exhausted within time if the rate continued." This makes the alert self documenting and helps the on call engineer understand what they're looking at.

Step 8: Write the tradeoff paragraph.
For the overall scheme, write a short paragraph (or structured table) recording: detection time for a representative incident at each alert's threshold, budget consumed before page at that detection time, and the known false alarm characteristics. This is the artifact that lets you revisit and tune the scheme deliberately rather than reactively.

Produce the Artifact.

Pitfalls.

Pitfall 1: The Single Fixed Threshold Alert
The tell: your alerting configuration has one rule: "page if error rate exceeds X%." It has been there since the service launched. Nobody remembers why X was chosen.
Fix: Ask what failure shapes this threshold catches and misses. Map it to a burn rate. Almost always, you'll discover it fires on blips (causing fatigue) and misses slow leaks (causing surprise budget exhaustion). Replace it with at least one burn rate based alert. Keep the fixed threshold only as a backstop, labeled as such, and set it high enough that it fires only in truly catastrophic scenarios the burn rate alerts somehow missed.

Pitfall 2: Only a Fast Burn Alert
The tell: you have one burn rate alert with a high threshold and a short window. The on call engineer has never been paged on a slow degradation, but every quarter there's a postmortem where "we didn't notice until the budget was nearly gone."
Fix: Add a slow burn alert with a long window and a lower threshold routed to a ticket queue. The slow burn doesn't need to wake anyone at 3 a.m., it just needs to surface the quiet leak during business hours, early enough to diagnose and fix before the budget is exhausted.

Pitfall 3: Only a Slow Burn Alert
The tell: your alert fires, but only after six hours. By the time the on call engineer gets the notification, the bad deploy has been running for six hours, the error budget is nearly gone, and customers have been filing complaints for hours.
Fix: Add a fast burn alert. The fast burn is your emergency brake for acute incidents. Without it, you're always six hours behind a bad deploy. The slow burn is still valuable, keep it, but it cannot serve as your early warning system for spikes.

Pitfall 4: Windows So Short They Fire on Noise
The tell: the fast burn alert fires two to four times per week. Post incident review almost always finds the error rate spike was self resolving, a single retry storm, a deployment health check hiccup, a momentary upstream blip. Engineers stop responding at full urgency.
Fix: Widen the fast burn window, raise the threshold, or add a multi window confirmation gate. Measure your baseline noise level, what is the highest burn rate you see over five minute windows on ordinary days with no incidents? Your threshold should be clearly above that floor. If a 5 minute window is too noisy, try 15 or 30 minutes and re evaluate.

Pitfall 5: Paging on Both Windows Independently with No Confirmation Logic
The tell: you have a five minute window alert and a thirty minute window alert, both set to page, and both fire independently. During an incident you get two pages, two acknowledge prompts, and engineers often respond to one thinking the other is covered. During noisy non incidents you get the five minute alert firing and resolving before the thirty minute alert fires, generating a second page for an event that is already over.
Fix: Decide which alert is authoritative for paging. Use multi window confirmation as a gate: both must fire before a page is sent. Or use the short window as the primary page and the long window as an escalation or confirmation signal rather than an independent paging condition. The goal is one clear signal per event, not a cacophony.

Pitfall 6: Copying Numbers Without Fitting Them to Your Window and Traffic
The tell: your burn rate thresholds and window lengths came from a conference talk or a book example. Nobody on the team can explain why those numbers were chosen. They've never been tuned.
Fix: Derive your thresholds from first principles. Start by asking "what budget consumption rate would I consider an emergency, and how long a window do I need to suppress noise at our traffic volume?" Compute the burn rate from those answers. Document the reasoning. Plan to revisit after your first few real incidents, the tradeoff paragraph in the artifact is meant to be a living document, not a one time exercise.

Terms Used.
Burn rate, A multiplier expressing how fast the error budget is being consumed relative to a rate that would exactly exhaust it over the full SLO window. A burn rate of 1 is exactly on budget; a burn rate of N means the budget will be exhausted in (1/N) of the window's remaining duration.
Burn rate multiplier, The numerical value of the burn rate; the factor by which actual budget consumption exceeds the sustainable rate.
Multi window multi burn rate alerting, An alerting architecture that runs at least two alert rules in parallel, each with a different observation window and burn rate threshold, to catch both fast, acute failure spikes and slow, sustained degradation.
Fast burn alert, An alert rule configured with a short observation window and a high burn rate threshold, designed to detect acute, high severity incidents quickly and page immediately.
Slow burn alert, An alert rule configured with a long observation window and a lower burn rate threshold, designed to detect chronic, moderate degradation that would drain the budget over days.
Detection time, The elapsed time between the start of an incident and the moment an alert fires. Shorter is better, but comes with tradeoffs against false alarm rate and budget consumed.
False alarm rate, The frequency at which an alert fires when no actual incident is occurring. High false alarm rates cause alert fatigue.
Fixed threshold alert, An alert that fires when a metric crosses a static value, independent of the SLO target, window, or how long the threshold has been exceeded. Blunt compared to burn rate alerting.
Budget consumption, The act of spending down the error budget through actual failures. Measured as a fraction of the total budget over a window.
Error budget, The amount of allowed unreliability implied by an SLO. If the SLO target is 99.9%, the error budget is 0.1% of events (or time, depending on the SLI).
Service Level Indicator (SLI), A quantitative measurement of service behavior from the user's perspective, typically a ratio of good events to valid events.
Service Level Objective (SLO), The chosen target for an SLI, set above the SLA, representing the reliability level the team aims to maintain.
Rolling window, A measurement window that continuously shifts forward in time, always covering the most recent N days, as opposed to a fixed calendar period.
Alert fatigue, The state in which on call engineers stop taking alerts seriously because too many turn out to be noise or low urgency, increasing the risk that real incidents are ignored.
Page, An alert that interrupts an engineer immediately, typically via phone call or pager, implying the situation requires urgent human action.
Ticket, A lower urgency alert artifact routed to a queue for review during working hours rather than requiring immediate interrupt response.
Actionable alert, An alert that, when it fires, provides a human with a clear and meaningful action to take. Alerts that fire without clear next steps erode trust.
Multi window confirmation, A technique in fast burn alerting where both a short window and a slightly longer window must simultaneously exceed the burn rate threshold before a page fires, reducing false alarms from brief spikes.
Budget tier (healthy/low/exhausted), Categories defined in the error budget policy (Rung 6) that describe the current state of the error budget and govern what behaviors, such as feature work velocity, are permitted.
Error budget policy, Pre agreed, written rules that specify what changes to process and velocity are triggered at each budget tier.

Going Deeper.

Read:
The SRE Workbook (Google, freely available online) contains a chapter on alerting on SLOs that walks through the multi window multi burn rate approach with worked examples. Read it as a source of reasoning patterns, not as a source of canonical numbers to copy.
Alex Hidalgo's Implementing Service Level Objectives covers burn rate alerting with particular attention to the tradeoffs for services with different traffic profiles.

Practice:
Take one SLO you own and compute the burn rate that would exhaust the budget in 24 hours, in 3 days, and in 7 days. Write those numbers down. Now look at your existing alerts: which burn rate tier does each one cover? What gap exists?
Simulate: take a week of historical error rate data and replay it through your proposed burn rate thresholds. How many times would each alert have fired? How many would have been real incidents versus noise?
Write the tradeoff paragraph from the artifact template for at least one existing alert, even if you don't change anything yet. Simply naming the detection time, budget consumed, and false alarm characteristics of your current scheme makes the next tuning conversation concrete.

Bridge to Rung 9:
An alert that fires is the beginning of the story, not the resolution. You've now designed a scheme that pages at the right moment with the right urgency. But a page arriving at 2 a.m. on an on call engineer who has no runbook, no dashboard, and no context is almost as bad as no page at all. Rung 9 covers the human infrastructure behind the alert: how to design a humane on call rotation that doesn't burn people out, how to write runbooks that guide the bleary engineer from "something is wrong" to mitigation in minutes, how to build dashboards that answer the specific questions the burn rate alert is asking (which SLI is burning? where is the failure?) rather than displaying every metric at once, and how to run blameless postmortems that turn each incident into a permanent improvement to all three. The alert fires; Rung 9 is what happens next.


Part 13. Oncall Runbooks Dashboards.

L09, On Call, Runbooks, and Dashboards That Answer Questions.
A perfect alert is useless if the woken human has no idea what it means or where to start: build the human and operational layer, rotation, runbook, dashboard, postmortem, that turns a page into a calm, fast fix.

Tier: Expert Lesson handle: Three linked artifacts for one alert, an on call expectation note (rotation shape, escalation chain, per shift page cap), a runbook (meaning, confirm impact, diagnostics, mitigations, escalation triggers), and a top down dashboard sketch.

Intuition.

Picture a well run emergency room at three in the morning.

The doctor on call did not walk in blind. Before the shift started, the charge nurse gave a handoff: who is in bay four, what their vitals have been doing for the last six hours, what the attending tried before going home, and where the crash cart lives. On the wall above every bay there is a laminated card: the triage protocol. It does not contain every fact in a medical textbook. It contains the six questions this doctor needs to answer in the first ninety seconds, is the airway clear, is the patient breathing, is there circulation, and the immediate actions for each answer. Behind the card is the detailed treatment protocol, also on the wall, not in a binder in a storage room two floors away.

Now picture the alternative: the same doctor, woken at three in the morning by an unidentified beeping machine. No label on the machine. No handoff from the previous shift. The patient chart is in another building. The doctor knows something is wrong, the machine is beeping, but has to figure out from first principles what the machine measures, whether the reading is actually bad, what the normal range is, and what to do about it. Every minute spent reconstructing context is a minute not spent fixing the patient.

Your on call engineer is that doctor. The alert is the beep. The runbook is the laminated card. The dashboard is the patient's chart on the wall. The blameless postmortem is the case review where the team asks "what did the system teach us tonight?" rather than "whose fault was this?"

When you design the operational layer, rotation, runbooks, dashboards, postmortems, you are building the ER, not just installing the beeper.

What's actually happening.

The on call rotation as a reliability artifact.

On call is not a punishment. It is a structured contract between the people who build a system and the users who depend on it at all hours. When that contract is designed badly, it becomes a slow motion harm: chronic sleep deprivation, learned helplessness ("the alerts are always noise so I stopped reading them"), hero culture ("only Alex knows this system"), and eventually attrition of the engineers who knew the most.

A humane rotation has several properties working together.

Coverage without single points of failure. The rotation needs at least a primary on call and a secondary. When the primary is overwhelmed, confused, or simply cannot reach a resource they need, there must be a named human they can call, not "escalate to your manager" as an undefined gesture, but "call Jordan's cell, Jordan owns the database cluster." Escalation paths should be written down, agreed to in advance, and tested at least once before anyone needs them in anger.

Each hop has a named human and a time based trigger, nobody has to judge in the moment whether the incident is "serious enough" to escalate.

Follow the sun where the team spans timezones. If your engineers are distributed across multiple continents, a single global rotation means someone is always on call during their sleep hours. Follow the sun hands the rotation off at the start of each regional business day. This is not always possible for small teams, but where it is achievable it dramatically reduces the sustained fatigue that degrades judgment. The handoff itself requires discipline: a written summary of what happened in the previous window, any ongoing incidents, and any alerts that fired but resolved without investigation.

Real compensation. Engineers who carry pagers outside business hours are providing a service. Whether that is compensated through explicit on call pay, time off in lieu, or reduced sprint load, the cost must be recognized and paid. Teams that treat on call as an invisible tax on top of full sprint commitments burn out their best people first, because the best people are paged most often.

Explicit rotation length. A week is the most common window. Longer than two weeks for a single engineer is usually too much. Shorter than three days means the handoff overhead becomes a significant fraction of the total rotation.

The per shift page cap: a hard number you treat as a bug.

This is the concept most teams learn only after something breaks badly.

Set a hard cap on how many pages a single on call shift should receive. A reasonable number is somewhere in the range of three to five actionable pages per twelve hour overnight window. The exact number is less important than the principle: if the cap is exceeded, that is a reliability bug in your alerting system, not evidence that your on call engineer needs to be tougher.

Ten pages a night is not a hard rotation. Ten pages a night means your alerts from rungs seven and eight are still broken. It means your burn rate thresholds are miscalibrated, or your fast burn alert is firing on transient spikes rather than genuine sustained burns, or you have symptom alerts that have decayed into cause alerts without anyone noticing. The alert noise is the problem. The human absorbing the noise is not the solution.

Track page counts per shift as a metric. Make it visible. If a shift exceeds the cap, that excess becomes a ticket with higher priority than the next feature. The on call engineer's report at the end of the shift should include: alerts that fired, which were actionable, which were noise, and what would need to change to prevent the noise from recurring. This is how the system eats its own feedback.

Runbooks: the laminated card.

A runbook is a short, opinionated document written for an engineer who has just been woken up, may be groggy, and needs to move in a specific direction within the first two minutes.

It is not documentation. Documentation is comprehensive. A runbook is decisive. It does not try to explain everything about the system. It answers the five questions that matter right now:

1. What does this alert mean?
Plain English, one paragraph. What is being measured, what threshold was crossed, and why that threshold was chosen. Not the query string. The human meaning. "This alert fires when we are burning our error budget at a rate that would exhaust it in under two hours. It means users are currently experiencing elevated error rates or latency."

2. How do I confirm real user impact?
Before touching anything, the on call engineer needs to know whether this is a real user facing problem or a false positive. Name the two or three signals that confirm impact. "Check the top line SLI panel in the service dashboard. If error rate is above X% for the last five minutes and the dashboard shows budget burn above Y%, the impact is real. If the SLI panel is green, this may be a false alarm, check alert channel history for duplicate fires and escalate if uncertain."

3. What are the first diagnostic steps?
Three to five steps, numbered, opinionated. Not "investigate logs." Specific. "Check the deployment history for the last two hours. If a deployment went out in the last ninety minutes, proceed to the rollback mitigation. If no deployment, check the database connection pool metrics."

4. What are the known mitigations?
Concrete, ordered from least invasive to most. Each mitigation should say what it does, how to execute it, and how to verify it worked. Common mitigations: rollback to the previous deployed version, fail over to a secondary region or replica, restart a specific service component, toggle a feature flag to disable a specific code path, shed load by temporarily rejecting low priority traffic.

5. When and how do I escalate?
Name the condition that triggers escalation ("if none of the above mitigations reduce error rate within fifteen minutes"), the name of the person or team to call, and the channel. Do not leave this implicit. "If unresolved after fifteen minutes, call the database team lead. Their number is in the internal directory under Database On Call."

A runbook without mitigations is a diagnostic guide. A runbook without escalation criteria is a trap that keeps a confused engineer spinning alone. A runbook that is longer than two printed pages is probably documentation that wandered in by mistake. Edit ruthlessly.

The relationship between a page and a runbook is this: a page without a runbook is a half finished alert. You made the decision to wake a human. You handed them a phone buzzing in the dark and then said nothing. Complete the thought. Write the runbook before you enable the alert.

The link is usually just an annotation carried on the alert itself:

Runbooks need maintenance. They rot. The mitigation steps that worked six months ago may no longer apply after a major infrastructure change. Assign ownership. Review runbooks during postmortems. Every time someone uses a runbook, they should ask: is this still accurate? If not, fix it before closing the incident.

Dashboards that answer questions.

The failure mode of dashboards is that they are built by people who love metrics. These dashboards display every metric the system exposes, arranged in the order the metrics were instrumented, which is usually the order the features were built, which has no relationship to the questions a human trying to fix something actually needs to answer.

The result is a wall of two hundred graphs. The graphs are all technically correct. The wall is useless at three in the morning.

A dashboard that answers questions is built backwards from the questions, not forwards from the metrics.

The top down principle. Start at the top with the highest level question: are users in trouble right now? The answer to this question should be immediately readable in the first row of the dashboard, SLIs for the key user journeys, error budget burn rate, budget remaining. Traffic light colors help. Trend arrows help. If the top row is green, an engineer can stop there for most pages. If something is red, they move down.

The second layer answers: where is the trouble? This layer breaks the top line SLI down by service boundary, region, or user segment, whatever partition is most likely to isolate the cause. If overall availability is degraded but the partition view shows it is entirely in one region, the diagnosis just narrowed by ninety percent.

The third layer answers: what is causing it? This is where you surface the leading indicators that historically correlate with the symptom above, database latency, upstream dependency error rates, queue depths, memory pressure, recent deployments. These metrics are causes, not symptoms. They belong on the third layer, not the first. Putting causes at the top is the dashboard equivalent of answering "yes, users are in trouble" with "the p99 of the internal cache miss rate is elevated."

Each section of the dashboard should have a label that is a question. Not "Availability Metrics." Instead: "Are users experiencing errors right now?" Not "Infrastructure." Instead: "Which layer is degraded?" The question form forces the builder to think about what decision the reader needs to make and ensures the metrics in that section actually answer it.

Time ranges matter. The default view should cover a window long enough to show the current incident in context, typically the last one to three hours. Budget remaining and budget burn panels should also show a longer window, the current SLO measurement window, so the engineer can see how much headroom remains. Both views are necessary: the short window shows the current state, the long window shows the consequence.

Avoid bottom up dashboards. A bottom up dashboard starts with infrastructure metrics and works upward. It is useful for capacity planning and deep forensics, but it is the wrong starting point for an on call engineer trying to determine whether users are affected. The harm is subtle: a bottom up dashboard trains on call engineers to think in terms of causes before they have confirmed symptoms, which leads to fixing things that are not the problem while the actual user facing issue continues.

Blameless postmortems: teaching the system.

A postmortem is not a ritual apology. It is not a document written to reassure management that someone was held accountable. It is an investment in the system's intelligence.

Blameless means: the postmortem explicitly assumes that engineers made reasonable decisions given the information and tools available to them at the time. If an engineer missed a signal that seems obvious in hindsight, the question is not "why didn't they catch it?" but "what about our system made that signal hard to catch?" If an engineer took an action that made the incident worse, the question is not "who authorized that?" but "what about our runbook or our tooling led to that action being the reasonable choice?"

This framing is not moral relativism. It is a recognition that systems fail due to accumulated gaps, in observability, in runbooks, in escalation paths, in dashboards, and that punishing the human who happened to be on call when the gap became visible does nothing to close the gap. It does, however, ensure that the next time a gap opens, the on call engineer hesitates to escalate, hides uncertainty, or avoids writing an honest postmortem.

A postmortem has a structure that keeps it actionable:

Timeline. A chronological sequence of what happened, when, and who did what. Not a narrative with editorial judgment, a log. This section is written from records: alert timestamps, deployment records, chat logs, metrics. Memory is unreliable under stress and gets more unreliable as time passes. Write the postmortem within forty eight hours.

Impact. Quantify what users experienced. What was the error rate or latency degradation? How long did it last? How much error budget was consumed? This section connects the incident back to the SLO framework so the team understands the incident's actual magnitude.

Root cause and contributing factors. This is where the five whys thinking lives. Start with the immediate technical cause and ask why at each layer. Contributing factors are the conditions that made the immediate cause possible, a runbook that pointed in the wrong direction, a dashboard that buried the relevant signal, a deployment that went out without adequate burn rate alerting in place.

What went well. Genuinely important. What did the team do that limited the damage? Which runbook step worked? Which alert fired at the right time? Reinforcing effective behaviors is as important as fixing gaps.

Action items. This is the part that makes a postmortem more than a historical document. Each action item should be: specific (not "improve alerting" but "add a slow burn alert for checkout latency SLI"), owned by a named person, and tracked to completion. Action items that improve SLOs, alert configurations, runbooks, or dashboards close the feedback loop. The system gets smarter. The same class of incident becomes less likely or less severe.

The failure mode of postmortems is when action items are written and never completed. The postmortem exists as a document that satisfies a process requirement but changes nothing. Track postmortem action items in whatever system the team uses for reliability work. Review them at a regular cadence. If an action item has been open for three months, either it is not actually important or it is blocked by something that needs to be surfaced.

The workflow (copy this).

Step 1, Design the on call rotation.
List every engineer who will participate. Determine shift length and rotation order. Identify the primary and secondary for each shift. Write the escalation chain: who does primary call when they need help, who does secondary call, and what is the threshold for escalating to management or external vendor support. Document the handoff format: what the outgoing on call must communicate to the incoming on call before their shift ends.

Step 2, Set and publish the per shift page cap.
Decide on a number (start conservatively, five actionable pages per twelve hour overnight window is a reasonable starting point). Publish it. Make page count per shift a visible metric. Declare that exceeding the cap generates a reliability ticket that is prioritized above feature work.

Step 3, Write the runbook for one specific alert.
Choose one alert that is currently enabled and either has no runbook or has a runbook that has not been reviewed in over six months. Write or rewrite it using the five section structure: meaning, confirm impact, diagnostics, mitigations, escalation. Have a second engineer read it cold and attempt to follow it without asking questions. Fix every point where they got confused.

Step 4, Sketch the top down dashboard.
Draw it on paper or a whiteboard first. Three layers: are users in trouble, where is the trouble, what is causing it. Identify the two or three metrics that best answer each layer for this specific service. Build the dashboard in your observability tooling, putting the question as the section title. Verify that an engineer unfamiliar with this service could answer "are users in trouble?" in under thirty seconds by looking at the first row.

Step 5, Run a tabletop exercise.
Before the next real incident, run a practice: show an engineer the dashboard as it looked during a past incident, give them the runbook, and ask them to walk through what they would have done. This surfaces gaps before they matter at three in the morning. Fix the gaps immediately.

Step 6, Commit to the postmortem loop.
For every incident that triggers a page and takes more than fifteen minutes to resolve, write a postmortem using the structure above. Assign action items. Track them to completion. Review open postmortem actions at a regular reliability review meeting.

Produce the artifact.

Three linked artifacts for one alert. Adapt the templates below to your actual service, alert, and team.

Pitfalls.

Pitfall 1: The runbook less page.
The tell: your alert fires, the on call engineer acknowledges it, and the first thing they do is ask in a chat channel "what does this alert mean?" Multiply this by every alert you have and every person who will ever be on call.
Fix: treat every enabled alert that lacks a runbook as a broken alert. It is not done. Disable it or write the runbook before you re enable it. No alert ships to production without a linked runbook.

Pitfall 2: The hero who never fixes the noise.
The tell: one engineer handles most of the pages because they are the only one who knows the system, and the page volume never decreases. The hero absorbs the noise and the team calls this "working."
Fix: page volume is a team metric, not a personal one. Make it visible. Require the hero to document their knowledge into runbooks. Require the team to rotate through on call even if others are slower initially, they will close gaps. The hero model is a single point of failure with a burnout timer attached.

Pitfall 3: The dashboard that shows everything and answers nothing.
The tell: the dashboard has fifty or more panels, there are no section headers, and when an engineer arrives in an incident they scroll for two minutes before finding the relevant signal.
Fix: delete panels that do not answer one of the three questions (are users in trouble, where, what is causing it). Move forensic metrics to a separate deep dive dashboard that is explicitly not the first stop in an incident.

Pitfall 4: The bottom up dashboard.
The tell: the first row of the dashboard shows infrastructure metrics, CPU, memory, disk I/O, and the SLI panels are somewhere in the middle. Engineers arrive in incidents and start asking "is this a CPU issue?" before confirming users are actually affected.
Fix: redesign top down. User facing SLIs and budget burn at the top. Causes at the bottom. If someone needs the infrastructure view, they click to a separate dashboard.

Pitfall 5: The blameful postmortem.
The tell: postmortems identify which engineer "caused" the incident. The word "should" appears frequently. Action items are things like "engineer X needs training." Participation in future postmortems drops.
Fix: reframe every "who failed" question as "what about the system made this failure easy to make?" The action items target the system: the runbook, the alert, the dashboard, the deployment process, the SLO threshold. People improve systems. Systems improve outcomes.

Pitfall 6: Postmortems with no fed back action items.
The tell: postmortems are written and filed. The same class of incident happens again six months later. Someone finds the old postmortem and the action items are still open.
Fix: action items from postmortems must be tracked in the same system as engineering work. They need owners and deadlines. Review them at your regular reliability review. Close the loop or explicitly decide the item is not worth doing, which is a decision, not a default.

Pitfall 7: On call with no escalation path.
The tell: the runbook says "escalate if needed" without naming who, how to reach them, or under what conditions. The on call engineer is reluctant to escalate because they do not want to seem incapable, and so they spin alone on an incident that needs two people.
Fix: write the escalation path explicitly in every runbook. Name names. Name channels. Set a time based trigger so the engineer does not have to make a judgment call about whether the incident is "serious enough", after N minutes without resolution, escalation is automatic.

Terms used.
On call rotation: A structured schedule that assigns specific engineers to be responsible for responding to pages during defined time windows, with an explicit primary secondary coverage model and a named escalation path.
Escalation path: A pre agreed, written chain of humans to contact when the current responder cannot resolve the incident alone, with named individuals, contact methods, and time based triggers.
Follow the sun: An on call model in which coverage is handed off across time zones so that each regional team covers during their own business hours, reducing after hours pages.
Per shift page cap: A hard limit on the number of actionable pages expected in a single on call shift, treated as a reliability bug in the alerting system when exceeded rather than a personal challenge for the on call engineer.
Runbook: A short, opinionated operational document written for an engineer responding to a specific alert; covers the alert's meaning, how to confirm real user impact, first diagnostic steps, known mitigations, and escalation criteria.
Mitigation: An action taken to stop or reduce user facing harm during an incident, distinct from root cause remediation; common examples are rollback, failover, and feature flag disable.
Rollback: Reverting a system to a previous deployed version to restore known good behavior.
Failover: Redirecting traffic from a degraded component to a healthy replica or alternative, typically used for databases, regions, or upstream services.
Dashboard that answers questions: A dashboard designed top down from the questions an on call engineer needs to answer (are users in trouble, where, what is causing it) rather than bottom up from available metrics.
Top down dashboard: A dashboard layout in which user facing SLIs and budget burn appear in the first row, diagnosis layers appear below, and causes appear at the bottom, structured as a decision tree.
Blameless postmortem: A structured incident review that treats engineers as having made reasonable decisions given available information, and identifies system level improvements rather than assigning personal fault.
Burn rate: The speed at which error budget is being consumed, expressed as a multiple of the sustainable baseline rate; covered in depth in rung 8.
Error budget: The total allowed unreliability within the SLO measurement window; covered in depth in rung 5.
SLI (Service Level Indicator): The specific measurement of user facing reliability, a ratio of good events to valid events, covered in rung 3.
SLO (Service Level Objective): The chosen reliability target expressed as a threshold on the SLI, covered in rung 4.
Alert fatigue: The state in which on call engineers receive so many low signal pages that they begin ignoring or reflexively acknowledging alerts without investigation.
Page: An interrupt priority alert that wakes or urgently notifies an on call engineer, reserved for conditions requiring immediate human judgment.

Going deeper.

Read:
The Site Reliability Engineering book (Google, freely available online), chapters on "Being On Call," "Effective Troubleshooting," and "Postmortem Culture" give the canonical treatment of these ideas from a large scale production environment. Read them as principles, not recipes; your context differs.
"The Checklist Manifesto" by Atul Gawande, the aviation and medicine parallels are directly applicable to runbook design. The argument for checklists under pressure is the argument for runbooks.
Your own team's postmortem archive, if one exists. Read the oldest ones and the newest ones. Are the same classes of failure repeating? That repetition is the shape of your system's most important gaps.

Practice:
Take one currently enabled alert that has no runbook or a stale runbook. Write it from scratch using the five section template above. Have someone who was not involved in writing it follow it on a past incident timeline. Measure how many points they get confused.
Pull the last thirty days of page data for your on call rotation. Plot page count per shift. Are there shifts that consistently exceed your target cap? What alerts fired in those shifts? Are those alerts actionable?
Draw your current dashboard's information hierarchy on paper before looking at the actual dashboard. Then look at the actual dashboard. Where do the two differ? Every gap is a place where the dashboard is not answering the question it should.
Run a blameless postmortem on a past incident, one that was previously reviewed blamefully or not reviewed at all. Try to reframe every "who did X wrong" as "what about the system made X the natural choice?" Notice what action items emerge that were invisible in the original review.

Bridge to rung 10: You now have all the components of a reliability practice, SLIs that measure user experience, SLOs with defensible targets, error budgets that govern velocity decisions, error budget policies that give the budget teeth, alerting that pages on symptoms and burns, and the operational layer that turns pages into calm resolutions. Rung 10 asks the question that precedes all of this: which services deserve this investment, and how do you make the case to a business that reliability at a given level is worth its cost? The final rung is about composition and scope, turning a set of techniques into a program that funds itself.


Part 14. Reliability Program.

Composing a Reliability Program That Funds Itself.
The master move is not a new technique: it is the judgment to assemble everything below into one coherent program where each piece is load bearing for the next, scoped to the services that deserve the machinery, and defended to the business in the language of cost and trade.

Tier: Master Lesson handle: An end to end reliability program dossier: which services get SLOs and which don't, per service SLI/SLO/window/budget/policy tier, the burn rate alert and on call/runbook/dashboard layer, and a VP facing defense of what reliability the business is and isn't buying.

Intuition.

Imagine you are the city manager of a mid sized city. You have a finite budget for emergency services, fire, ambulance, police. You cannot prevent every fire, every cardiac event, every crime. The city's voters know this, even if they don't say it out loud. What they expect is not a perfect city. What they expect is a defensible allocation: the highest risk neighborhoods get more fire stations, the busiest intersections get more traffic enforcement, ambulances are stationed where response time matters most. If a council member asks why the east side has two fire stations and the west side has one, you can answer with data, incident rate, building density, drive time to the nearest hospital. The budget is not infinite, and it is not random. It is deliberate.

That is what a reliability program is. Not a promise of perfection. Not a moral commitment to never failing your users. A deliberate allocation of finite engineering attention, infrastructure cost, and on call pain to the risks that matter most, defensible to the people who fund it.

The city analogy breaks down in exactly one place, and it is instructive: cities rarely get to tell taxpayers "we deliberately chose not to protect this neighborhood because the cost benefit math didn't work." Reliability engineers do get to say this, and they should. An internal batch job that reruns cleanly if it fails does not need a pager, a burn rate alert, a tiered error budget policy, or a runbook. Forcing that machinery onto it wastes time and, worse, trains your team to see the alert and runbook system as bureaucratic noise. When everything has an SLO, nothing does.

Everything you have built on rungs one through nine, the SLI that measures what users feel, the target anchored to measured reality, the budget that flips the target into allowed failure, the policy that gives the budget teeth, the symptom based alerts that watch the budget burn, the on call rotation that is humane enough to stay sharp, the runbooks that tell on call what to do, the dashboards that answer questions top down, the postmortems that feed learning back, all of it coheres only when two master level judgments frame it.

Master move one: scope. Decide which services even enter the program. Not everything. Fewer than you think.

Master move two: defense. Sit across from a skeptical VP and explain in their language, cost, risk, trade, what reliability the company is buying, what it is deliberately not buying, and how the error budget converts that into daily engineering behavior.

Without scope, you have a collection of locally sensible artifacts that produce no global outcome. Without defense, you have a program that no one funds, enforces, or respects. With both, you have a reliability program that funds itself, because the business can see exactly what it is paying for and why.

What's actually happening.

The recurring failure: locally sensible, globally incoherent.

Most reliability work fails not because any individual piece is wrong but because the pieces don't reference each other. You find a precise SLI with no target attached, someone thought carefully about what to measure, then stopped. You find an SLO with no watched budget, someone set a target, perhaps in a quarterly planning doc, then never computed the error budget or watched it drain. You find an error budget with no policy, the budget is displayed on a dashboard, occasionally noted in a standup, but no one has written down what happens when it reaches fifty percent. You find gorgeous burn rate alerts pointing at no runbook, on call is paged, sees the alert, and opens a browser tab to figure out what to do from scratch. You find a meticulous runbook for an alert that no longer fires.

The antidote is to treat each piece as explicitly load bearing for the next.

The coherence chain:
The SLI measures what users actually feel (not what is convenient to instrument). Without this, the SLO is a guess.
The SLO target is set from measured baseline, not from aspiration. Without this, the error budget is fiction.
The error budget is computed directly from the SLO. Without this, the budget policy has nothing to enforce.
The error budget policy specifies pre agreed behavior at each tier, healthy, low, exhausted. Without this, the budget is a number that everyone watches and no one acts on.
The burn rate alerts watch the budget drain, both fast and slow. Without this, you learn about exhaustion after the fact.
The alerts point at runbooks that tell on call exactly what the alert means and what to do. Without this, response time stretches and errors compound.
The runbooks and alerts feed postmortems when the budget takes a real hit. Without this, the same incident recurs.
Postmortems update the SLI spec, the SLO target, the runbooks, and the policy. Without this, the program is static and rots.

Each arrow in that chain is a dependency. Break any one of them and the pieces downstream become decorative.

Unlike the numbered list above, the loop back at the end is the point, a program that doesn't feed postmortems back into the SLI spec just re runs the same failure next quarter.

Scoping: which services enter the program.

The word "critical" is overused and under defined. For scoping purposes, a service earns the full reliability program treatment when at least one of the following is true:

A real user's experience is directly degraded. If the service fails and a human sitting at a browser or mobile app immediately notices, a checkout fails, a search returns nothing, a message does not send, the service is user facing and earns the full stack. The cost of getting this wrong is visible to the customer and, downstream, to revenue or trust.

A downstream user facing service has no tolerance for its failure. Some internal services are invisible to users but are so deeply in the critical path that their failure immediately propagates to something users do feel. A payment processing microservice, an authentication service, a pricing engine that every product page calls synchronously, these earn the full treatment even though no user ever sees their name.

There is a contractual consequence. If you have an SLA with a customer that references a particular service, that service earns the full program by definition. The SLA is the business's exposure.

Services that do not meet these criteria may still deserve basic monitoring and alerting, but they do not earn the full SLI SLO budget policy burn rate runbook stack. An internal reporting job that produces a CSV once a night, where the consumer simply reruns it if it fails, this gets a ticket if it misses its window, not a pager. An internal cache warming job that degrades gracefully if skipped, monitored, not SLO'd.

The practical output of scoping is a two column table: services in scope (with the full program) and services out of scope (with a brief rationale for why). This table is a living document. As your product changes, scope changes. A feature that was internal only and rererunnable may become a user facing critical path when a new product launches. When that happens, you add it to scope. When a service is retired or becomes fully redundant, you remove it.

Different rigor for user facing vs internal dependencies.

Even among services that earn some SLO treatment, the depth of the program scales with exposure. A user facing checkout service gets:
An SLI measured from the real user's vantage point, ideally via real user monitoring supplemented by synthetic probing.
A latency SLI at the p99 or p99.9 level, not just availability.
A tight error budget policy with a defined feature freeze trigger.
Burn rate alerting on both fast and slow burns, with defined escalation.
A tested runbook with a named on call rotation.
A regular postmortem cadence even for near misses.

An internal authentication service that user facing services depend on might get:
An availability SLI measured from an internal synthetic probe.
A latency SLI at p95.
An error budget policy with a single tier (exhausted = freeze).
A fast burn alert only (a slow burn here is a product problem, not an incident).
A lightweight runbook.

An internal batch pipeline that isn't time sensitive might get:
A completeness SLI (did the job finish within its allowed window?).
No burn rate alerting, a ticket level alert if it misses the window three times in a row.
No pager. No formal runbook. A wiki page.

The rigor scales with the blast radius and the urgency of the response required.

The VP defense: reliability as a costed trade.

This is the piece that most reliability engineers skip, and it is the piece that determines whether the program actually runs. If the VP of Engineering or VP of Product cannot answer the following questions, your program is decorative:
What reliability are we buying for this service? (What is the SLO, and what does it mean in plain English, how many minutes of badness per month is acceptable?)
What reliability are we deliberately NOT buying? (Why not 99.99% instead of 99.9%? What is the cost difference, and why is that cost not worth it at current scale and user sensitivity?)
How does the error budget convert into daily engineering behavior? (What happens when the budget is healthy vs low vs exhausted? Who decides? How do engineers know which tier they're in today?)
What does a budget exhaustion event look like, and what happens next? (This is not a fire drill scenario. This is the business confirming it understands the trade it has made.)

If your VP cannot answer these questions, the error budget policy cannot be enforced. When the budget drains and you come to the VP saying "we need to freeze feature work," the VP's instinct will be to override you unless they already bought in to the framework. The buy in has to happen before the crisis, not during it.

The defense is not a one time presentation. It is a recurring checkpoint, at product planning, at incident retrospectives, when the scope table changes. The program stays funded because the business keeps understanding what it is paying for.

The single most effective reframe for a skeptical VP is this: reliability is a product feature with a price and a budget, not an absolute or a moral virtue. When you frame it as "we owe our users 100% reliability," you have set yourself up to fail and to feel bad about it. When you frame it as "we are delivering 99.9% availability, which costs X in engineering time and Y in infrastructure, and we have chosen not to deliver 99.99% because the marginal cost is Z and user research shows users cannot distinguish the difference at our current scale," you have made a defensible business decision. The budget is the mechanism by which that decision governs daily behavior.

Having SLOs vs running a reliability program.

The difference between having SLOs and running a reliability program is the difference between owning a gym membership and having a training regimen. The gym membership is a precondition. The training regimen is what changes your fitness.

A reliability program has:
An owner. Someone whose job includes maintaining the scope table, reviewing the SLO targets at defined intervals, enforcing the error budget policy, and presenting the program's health to the business.
A cadence. Postmortems happen. SLO reviews happen. Scope reviews happen. Not ad hoc, scheduled.
A feedback loop. Information from postmortems changes SLI specs, SLO targets, runbooks, and policies. The program learns.
Business integration. The error budget policy is referenced in sprint planning. A low or exhausted budget is a first class input to prioritization, not an afterthought.

Without these four things, what you have is a collection of documents and dashboards. The documents and dashboards may be excellent. They are not a program.

The workflow (copy this).

This is the end to end workflow for composing a reliability program from scratch. Use it as a checklist or as a template for onboarding a new service.

Step 1: Inventory all services.
List every service your team owns or co owns. Be complete, include batch jobs, internal APIs, and platform components, not just the obvious user facing products. At this stage you are not deciding what gets SLOs. You are making sure nothing is invisible.

Step 2: Apply the scoping criteria.
For each service, answer: Does a real user feel its failure? Is it a critical dependency of something a real user feels? Is there a contractual consequence? Mark each service as in scope (full program), in scope lightweight (basic monitoring and ticket level alerts), or out of scope (operational monitoring only, no SLO machinery). Write a one sentence rationale for each out of scope decision.

Step 3: For each in scope service, define the SLI.
Write the SLI as a ratio: good events over valid events, with explicit thresholds (what counts as good?), explicit exclusions (what events are not valid?), the measurement vantage point, and the percentile if latency is involved. Validate that the SLI measures what a user actually experiences, not what is convenient to instrument.

Step 4: Set the SLO target and window.
Anchor the target to measured baseline, start with where you actually are, then decide whether to tighten. Choose a window (rolling 30 day is the most common starting point for operational use; calendar windows for contractual use). Document why you chose the specific target and why not higher.

Step 5: Compute the error budget.
The budget is the allowed failure implied by the SLO over the window. Express it in the unit that is most useful for the team, percentage, event count, and time are all valid, and the most useful expression is usually time because humans understand "we have 43 minutes of badness remaining this month" better than they understand "we have 0.042% of events remaining."

Step 6: Write the error budget policy.
Define at minimum three tiers: healthy (budget 50% remaining), low (budget 10, 50% remaining), and exhausted (budget 10% remaining or fully consumed). For each tier, specify: what changes in feature work pacing, who is notified, what reliability investments are prioritized, and what the escape hatch is if the policy needs to be overridden in a specific quarter (and who can invoke it). Get explicit sign off from Engineering and Product leads before the policy goes live.

Step 7: Configure the burn rate alerts.
Implement multi window multi burn rate alerting: a fast burn alert (catches a sharp outage that will exhaust the budget within a few hours) and a slow burn alert (catches a sustained degradation that will exhaust the budget over days). Confirm that each alert has a named owner and points to a runbook. Do not activate an alert without a runbook.

Step 8: Write or validate the runbooks.
For each alert, the runbook must answer: What is this alert? What does it mean about the user experience right now? What are the first three things on call should do? What are the escalation steps if those don't resolve it? Where is the relevant dashboard? Test each runbook in a tabletop exercise before the alert goes live.

Step 9: Wire up the on call rotation and dashboard.
Confirm the on call rotation covers the service, escalation paths are defined, and the per shift page expectation is reasonable (a rotation that gets paged eight times a shift is not a reliability program, it is an attrition engine). Confirm the dashboard is top down: SLO health and budget remaining at the top, then the SLIs that feed them, then the symptoms, then the causes. The dashboard answers questions; it does not display everything.

Step 10: Write the VP defense.
Produce a one page (or one slide) summary for each in scope service: the SLO in plain English (what we're promising, what that means in minutes of badness per month), the cost of delivering it (rough engineering time, infra spend), why we chose this target and not higher, and what happens in each budget tier in terms of team behavior. Present this before the program goes live. Revisit it at each quarterly planning cycle.

Step 11: Schedule the feedback loop.
Put the following on the calendar now: monthly SLO review (is the target still calibrated to reality?), quarterly scope review (has the product changed enough to change scope?), postmortem cadence (every significant budget draw triggers one), and annual policy review (does the budget policy still match how the business is making velocity vs reliability trades?).

Produce the artifact.

The artifact for this lesson is the reliability program dossier. Below is the template. Fill it in for each service in your scope table.

Fill one of these for every in scope service. The collection of filled dossiers is the reliability program. A program where every service's dossier is current and every link resolves is a healthy program. A program where three services have no policy owner, two runbook links are 404, and the last scope review was fourteen months ago is not a program. It is archaeology.

Pitfalls.

Pitfall 1: SLOs on everything, the dilution trap

The tell: your scope table has forty seven services marked in scope for the full program. On call gets paged for a reporting cron job. Engineers roll their eyes during SLO review because half the services have never had a real incident and the SLO docs were written by an intern and never touched again.

Fix: apply the three scoping criteria strictly. When in doubt, start with lightweight scope and promote to full scope when the service actually causes user pain. It is easier to expand scope than to convincingly deprioritize a service that already has a full SLO stack, removing it feels like lowering standards, even when it is the right call.

Pitfall 2: SLOs on nothing critical, the gap trap

The tell: the payment service has had three outages this quarter, each causing a support flood, and there is no SLO, no burn rate alert, and no runbook for it. Someone always says "we know it's important, we just haven't gotten to it."

Fix: if a service causes a customer support spike when it fails, it is in scope. Start with a rough SLI and a loose SLO, get the alert and runbook live, then iterate. An imperfect SLO that is watched and enforced is infinitely more valuable than a perfect SLO that doesn't exist yet.

Pitfall 3: Incoherent pieces that don't reference each other

The tell: the SLO is in a wiki page, the error budget is in a Grafana panel that nobody looks at, the budget policy is in a Notion doc that predates the current SLO target, the burn rate alert fires into a Slack channel that the on call rotation doesn't watch, and the runbook is a Google Doc that hasn't been updated since the service was rewritten six months ago.

Fix: the dossier format above exists specifically to force coherence. Every piece references every adjacent piece. Run a link audit before declaring the program live: every alert points to a runbook, every runbook points to a dashboard, every dashboard shows the SLO and budget, every policy references the SLO and is signed by the right owners.

Pitfall 4: Reliability framed as a moral absolute, not a costed trade

The tell: your VP says "of course we want five nines" and you say "yes, absolutely" and then you spend the next six months trying to achieve an SLO that no one actually costed, that your infrastructure cannot deliver without a major rebuild, and that your users cannot distinguish from four nines anyway.

Fix: the VP defense is not optional. It is the moment where you make the trade explicit and get agreement before the cost is incurred. The question to ask out loud: "Are we confident that the marginal user experience improvement from this additional nine justifies the engineering cost?" If the answer is uncertain, that uncertainty is the conversation to have now, not after the engineering work is done.

Pitfall 5: No VP buy in means the budget can't enforce

The tell: the error budget exhausts, the error budget policy says feature freeze, and the VP overrides it because there is a key customer demo next week. This happens once. Then it happens again. Then the policy is understood by everyone to be advisory, not binding. Burn rate alerts stop being actioned. The program rots.

Fix: VP buy in is not a presentation. It is a signed policy. The policy should be a living document with a named approver from Engineering leadership and Product leadership. When the VP overrides the policy, they are invoking the escape hatch, a documented, acknowledged exception, not an ad hoc veto. The escape hatch is fine. An undocumented veto kills the program.

Pitfall 6: Copying another org's program without scoping to your services

The tell: you read a published reliability post from a large tech company, adopt their SLO targets (99.9% for all services, because that's what they use), their burn rate alert thresholds (because they published the math), and their policy tiers (because they described them in a talk). Six months later, your SLOs are consistently met without any engineering effort (they were set too loose), your burn rate alerts fire constantly (the thresholds are tuned for traffic volumes very different from yours), and your policy tiers don't match how your company actually makes velocity vs reliability decisions.

Fix: every number in your program should be derived from your measured baseline, your traffic patterns, your user sensitivity, and your business context. Use published programs as structural inspiration, not as parameter templates.

Pitfall 7: Never revisiting scope as the product changes

The tell: you did a scope review eighteen months ago when the product was a single tenant SaaS. Since then you launched a mobile app, a public API, and a white label enterprise product. The scope table still reflects the original architecture. Three services that are now critical user facing paths have no SLO. Two services that were deprecated eight months ago still have active burn rate alerts and on call runbooks.

Fix: the quarterly scope review is not optional. Product changes change the blast radius of service failures. The scope table must track the product, not the snapshot of the product at program inception.

Terms used.
Reliability program: the complete, coherent assembly of SLIs, SLOs, error budgets, budget policies, burn rate alerts, on call rotation, runbooks, dashboards, and postmortems, operated with a named owner, a defined cadence, and business buy in. Distinct from having individual reliability artifacts.
Service scoping (SLO eligibility): the decision process that determines which services enter the full reliability program treatment and which receive lighter or no SLO machinery. Scoping decisions are based on user facing impact, position in the critical path of user facing services, and contractual exposure.
User facing vs internal dependency: a user facing service is one whose failure is directly perceptible to a human user. An internal dependency is a service whose failure only matters because it propagates to a user facing service. Both may earn SLO treatment; user facing services typically earn deeper treatment.
Reliability as a product feature: the framing that reliability has a cost (engineering time, infrastructure, on call burden) and a benefit (user satisfaction, reduced churn, contractual compliance), and that the right level of reliability is determined by the cost benefit trade at a given scale and user sensitivity, not by aspiration or moral obligation.
SLI (Service Level Indicator): the quantitative measurement that captures what the user actually experiences, expressed as a ratio of good events to valid events, with explicit thresholds and measurement vantage point.
SLO (Service Level Objective): the chosen target for the SLI, expressed as a percentage over a defined window. The internal commitment the team makes to itself. Sits above the SLA to preserve a margin.
SLA (Service Level Agreement): the external, contractual commitment to a customer, with defined consequences for breach. Set below the SLO to give the team a buffer.
Error budget: the allowed failure implied by the SLO over its window. Computed as (1 SLO target) no window length. Expressed in time, event count, or percentage depending on what is most actionable for the team.
Budget consumption: the fraction of the error budget that has been spent over the current window by actual bad events.
Budget remaining: the fraction of the error budget not yet spent. When this reaches zero, the SLO has been violated.
Error budget policy: the pre agreed, tiered set of rules that govern how engineering and product behave at each budget tier (healthy, low, exhausted). Requires sign off from both Engineering and Product leads to be enforceable.
Budget tier (healthy/low/exhausted): the three canonical states of the error budget, each triggering different behaviors. Healthy: normal velocity. Low: reliability work elevated. Exhausted: feature freeze.
Feature freeze: the state in which no new feature work ships until the error budget recovers, triggered by the exhausted tier of the error budget policy.
Escape hatch: the documented mechanism by which an authorized leader can override the error budget policy for a specific, time bounded reason, with explicit acknowledgment that the normal policy is being suspended.
Policy owner: the named person or role empowered to invoke the escape hatch and responsible for maintaining the error budget policy document.
Burn rate: the rate at which the error budget is being consumed relative to the rate it would need to be consumed to exactly exhaust at the end of the window. A burn rate of 1 means you are exactly on track. A burn rate of 14 means you are consuming the budget 14 times faster than sustainable.
Multi window multi burn rate alerting: an alerting approach that requires simultaneous confirmation of a high burn rate at both a short window (catches current spike) and a longer window (confirms it's not a transient noise spike) before firing. Reduces false alarm rate dramatically.
Fast burn alert: fires when the burn rate is high enough that the entire error budget will exhaust in a matter of hours. Warrants an immediate page.
Slow burn alert: fires when the burn rate is elevated but not catastrophic, the budget would exhaust in days, not hours. May warrant a page or an urgent ticket depending on tier.
Symptom based alert: an alert that fires on a user observable degradation (elevated error rate, slow responses) rather than on a cause (high CPU, unhealthy container). Symptoms are what on call should be paged for; causes are what they diagnose after waking up.
Runbook: the living document, attached to a specific alert, that tells on call what the alert means, what the first steps are, where the relevant dashboard is, and how to escalate. Updated after every incident where it was inadequate.
On call rotation: the scheduled assignment of engineers to be available to respond to pages for a defined service, with defined escalation paths and per shift page expectations.
Blameless postmortem: a structured retrospective after a significant incident that focuses on what happened, why the system allowed it, and what changes will prevent recurrence, not on who made a mistake.
Top down dashboard: a dashboard organized from the user's experience down to the underlying causes: SLO health and budget remaining at the top, then the SLIs, then the symptoms, then the causes. Answers the question "are we meeting our SLO right now?" in the first glance.
Availability SLI: an SLI that measures the fraction of requests that were served successfully (non error response within a latency threshold, typically).
Latency SLI: an SLI that measures the fraction of requests that were served within a defined time threshold, typically at a high percentile (p99, p99.9).
Correctness SLI: an SLI that measures whether responses are accurate, not just returned. Used for data pipelines and APIs where returning a wrong answer is as bad as returning an error.
Freshness SLI: an SLI that measures how current the data served is, relative to a defined staleness threshold. Used for data pipelines and caches.
Rolling window: a measurement window that moves continuously, a rolling 30 day window at any given moment covers the trailing 30 days. Preferred for operational alerting because it avoids cliff effects at calendar boundaries.
Calendar window: a measurement window aligned to a calendar period (calendar month, quarter). Preferred for contractual SLAs and planning cycles.
Alert fatigue: the state in which on call engineers stop treating alerts as meaningful signals because too many alerts fire for non urgent, non actionable, or noise level events. Alert fatigue is the most common cause of real incidents going unnoticed.
Dev versus ops conflict: the structural tension between engineering teams that want to ship features fast and operations or reliability teams that want to slow down to protect reliability. The error budget policy resolves this conflict by making the trade explicit and pre agreed, governed by data rather than negotiation.
Velocity vs reliability tradeoff: the fundamental tension between moving fast (which consumes error budget through breakage) and moving reliably (which preserves error budget but slows delivery). The error budget is the mechanism by which this tradeoff is made explicit and governed.
Measurement vantage point: where in the system the SLI is measured. Client side (real user monitoring) is closest to the user. Synthetic probes simulate user behavior from external points. Server side or load balancer measurement is farthest from the user but easiest to instrument. The choice affects what the SLI actually captures.
Real user monitoring (RUM): instrumenting actual user sessions to measure what real users experience, as opposed to synthetic tests that simulate user behavior from controlled probes.
Number of nines: the common shorthand for SLO target precision, 99% is two nines, 99.9% is three nines, 99.99% is four nines. Each additional nine costs roughly ten times more to achieve.

Going deeper.

Read:

The original Google SRE Book chapters on service level objectives and error budgets remain the clearest canonical exposition of why reliability is a ratio and how the error budget governs behavior. Read them not for the specific numbers but for the reasoning structure.

The follow on Workbook (also from Google) is more practical: it includes worked examples of SLI and SLO specifications across different service types, and the policy and postmortem chapters are directly applicable.

For the business defense framing, reliability as a costed product feature, the literature on service design and value stream thinking (particularly around product thinking for infrastructure) gives useful vocabulary. The concept of treating reliability the same way a PM treats a feature, with a cost, a benefit, a roadmap, and a prioritization framework, is relatively recent in the SRE world but is now the dominant framing in mature reliability programs.

Practice:

Take the scope inventory exercise seriously. If you work on a real service, list every service your team touches. Apply the three scoping criteria with a colleague. You will almost certainly find at least one service that is in scope but has no SLO, and at least one service that has an SLO but probably doesn't deserve the full stack. That gap is the first thing to close.

Write the VP defense before you build the rest of the program, not after. The discipline of explaining in plain English what reliability the business is buying, and what it is not, will surface disagreements early. Disagreements surfaced early are features. Disagreements surfaced during a budget exhaustion incident are disasters.

Run a link audit on any existing reliability program you have. For every burn rate alert: does it point to a runbook? Is the runbook current? For every runbook: does it point to a dashboard? Does the dashboard answer the question "are we meeting our SLO right now?" in one glance? For every SLO: is there a budget policy? Does the policy have named owners and signatures? The audit will tell you whether you have a program or a collection of artifacts.

Bridge:

You have reached the capstone. The ten rungs of this ladder describe a complete discipline. Rung one told you that reliability is a number, not a vibe. Rung ten tells you that a number without a program is still just a vibe, a precise one, but unenforceable, unfunded, and impermanent.

The engineers who run the best reliability programs are not the engineers who know the most formulas. They are the engineers who can explain, to a skeptical VP on a Monday morning after a bad weekend, exactly what happened, why the program predicted it, what the business agreed to when it chose this SLO, and what changes will prevent recurrence, all without apologizing for the incident, all without promising perfection, and all while pointing to a living document that the VP signed six months ago.

That is reliability engineering at the master level. Not chasing perfect uptime. Composing a program that knows what it is buying, knows what it is not buying, and funds itself because the business can see exactly what the trade is worth.


Part 15. Debug.

SLOs, Error Budgets & Alerting: Debugging at Staff Level.
When the reliability apparatus itself misbehaves, the SLI lies, the pager screams at nothing, the budget drains for no reason, you are debugging the measurement, not just the service. This is the playbook for cornering those bugs without burning the very budget you're trying to protect.

Most debugging guides assume the thing you're chasing is a broken feature. In this domain the thing you're chasing is often the instrument: an SLI that reads red while users are fine, an alert that pages for a metric that itself broke, a burn rate rule that's mathematically correct and operationally useless. The whole job leans on the vocabulary from concepts.md, SLI, SLO, error budget, burn rate, symptom vs. cause, so if those aren't reflexes yet, start there. Everything below assumes you can already name which link of the chain you're standing on.

The staff level distinction: a junior debugs the outage; a staff engineer also asks "did my measurement tell the truth about that outage, and if not, that's a second bug." Both matter. This page covers both, because in this domain they're tangled together, you are frequently using a possibly broken instrument to diagnose a possibly broken service, and untangling which is which is the actual skill.

How this layer fails.

The failures here are not generic crashes. They are characteristic pathologies of a measurement and notification system laid over a live service. Learn to recognize them by shape:
The lying SLI. The number is green and users are hurting, or the number is red and users are fine. The instrument disagrees with reality. Almost always this is a valid set or vantage point bug (Rung 3, L03): you're counting health check pings as real traffic, measuring at the load balancer and missing the client, or including cancelled requests that inflate the denominator. The SLI is computing something precisely, just not the thing users feel.
Alert fatigue collapse. The pager fires so often for things that didn't matter that responders are trained to swipe it away half asleep, and the one page that mattered gets the same dismissive swipe (Rung 7, L07). This is a slow motion failure of the whole alerting system, and it looks like "our on call is careless" when it's really "our alert set is noise."
The metric broke not the service page. A scrape gap, a dropped exporter, or a relabeling change makes the metric read zero traffic. Depending on how your query is written, zero traffic reads as either perfect health (division by a tiny denominator) or total outage (no good events). You get paged for an outage that never happened, or worse, you don't get paged for one that did.
Burn rate misfire. The multi window, multi burn rate scheme (Rung 8, L08) is subtle math, and it fails in subtle ways: a fast burn rule with too short a window fires on every harmless blip; a slow burn rule with too generous a threshold sleeps through a real leak; the short confirmation window is missing, so you cry wolf. The rule is often arithmetically right and operationally wrong.
Window and clock artifacts. A rolling 28 day window means one bad afternoon lingers in the math for a month (Rung 4, L04); a calendar window resets on the 1st and suddenly your budget looks full for no reason anyone did. Timezone mismatches between the query window and the billing window make a breach appear or vanish depending on where midnight is. The budget "moved" and nobody deployed anything, the clock moved.
The orphaned alert. A beautiful burn rate page fires, wakes the right person, and points at no runbook, or a runbook that describes a system that no longer exists (Rung 9, L09). The detection worked; the response was never wired. This is a failure you only discover at 3 a.m., which is the worst possible time to discover it.
The incoherent program. Each piece is locally fine and globally broken (Rung 10, L10): a precise SLI nobody set a target for, a budget with no policy so blowing it changes nothing, gorgeous alerts pointing at a numb on call. Nothing is "wrong" and yet the whole thing doesn't govern behavior. This is the hardest failure to see because every component passes its own test.

The triage sequence, the first fifteen minutes.

When a page fires or a number moves, the order you look in is not arbitrary. Each step is chosen to answer the cheapest disqualifying question first, the one most likely to tell you "you're chasing a ghost, go back to bed" before you sink an hour into diagnosis.

First: is the pain real? Confirm user impact before anything else. Open the SLO/budget dashboard, not the logs. Read the SLI and the burn rate directly. The single most valuable question in this entire domain is "are actual users actually hurting right now?", because if the answer is no, you may be debugging a broken instrument, not a broken service, and the whole tempo changes. You look here first because it's the fastest way to disqualify a false alarm, and false alarms are the most common thing you'll be woken for.

Second: is the instrument trustworthy? Before you believe the red number, sanity check the denominator and the freshness. Is traffic volume normal, or did it drop to near zero (a scrape gap masquerading as an outage)? Is the metric fresh, or are you looking at a stale series that stopped updating ten minutes ago? You do this second because a broken instrument will send you diagnosing a phantom, and five seconds of "is this number even alive?" saves an hour of chasing it. Trust the users over the graph, but verify the graph before you trust it over the users.

Third: read the burn rate to set your tempo. Once you believe the pain is real, the burn rate tells you how much trouble you're in and therefore how fast you must move (Rung 8, L08). A fast burn, tens of times normal, means the budget is draining in real time and you mitigate now, root cause later. A slow burn means you have hours; you can diagnose calmly. You read this third, after confirming reality, because tempo is the decision that governs every subsequent choice, it decides whether you're in "stop the bleeding" mode or "understand the wound" mode.

Fourth, and only now: drop to the cause layer. Diagnostic dashboards, then tracing, then logs. Never a cause first. The reason for this order is the entire thesis of Rung 7: causes are for diagnosis, symptoms are for deciding to care. Reaching for CPU graphs or logs before confirming user impact is how you spend fifteen minutes learning that a disk was 90% full while it was hurting exactly nobody.

The discipline of this sequence is that steps one and two are about the instrument, and only steps three and four are about the service. Half of your 3 a.m. pages die at step one or two, and knowing that is what lets a staff engineer stay calm while a junior spirals into a codebase that was never the problem.

Localizing the fault, cutting the search space in half.

Diagnosis in this domain is bisection, and the domain gives you specific, powerful cuts. Each one halves the space along a different axis:

Cut One, instrument vs. reality. The first and most important bisection: is the bug in the service or in the measurement of the service? Compare two independent vantage points. If real user monitoring (what the browser felt) disagrees with the load balancer SLI, the fault is in your instrumentation, not the service (Rung 3). If a synthetic probe on the critical path succeeds while the SLI reads failure, again, suspect the instrument. This one cut routinely eliminates half of all "incidents," because half of them are the apparatus lying.

Cut Two, by SLI dimension. A service usually has two or three SLIs, availability, latency, correctness, freshness. Which one moved? If availability is fine but latency's p99 blew out, you've already excluded whole classes of cause and pointed at slow dependencies, not errors. If correctness moved but availability didn't, you're serving fast wrong answers, a completely different hunt. The dimension that broke is a signpost pointing at a family of causes.

Cut Three, by time, against the deploy log. When exactly did the number start moving? Line the inflection point up against your deploy/config change timeline. A budget that started burning at 14:03 and a deploy that landed at 14:02 is not a coincidence you need a trace to confirm. Most reliability regressions are someone changed something; bisecting on time against the change log is the single highest yield cut, and it's nearly free.

Cut Four, by slice. Split the SLI by dimension: region, shard, customer tier, endpoint, client version. Is all traffic hurting, or just one region behind one slow database shard, or just one endpoint, or just the users on last week's mobile build? A symptom that localizes to one slice has just handed you the fault domain. The staff move is to have these split able labels already on the metric before the incident, you can't slice by a dimension you didn't instrument.

Cut Five, request path vs. never a request. Tracing shows you the path of requests that made it into the system. If the traces for the failing window look clean, suspect the things that never became a request: DNS failures, TLS handshake deaths, connections dropped at the edge, the CDN. The absence of a trace for the failure is itself a strong cut, it says "look below the instrumentation, at the front door."

The hard bugs.

These are the classic nightmares of this domain, the ones that eat afternoons and humble senior engineers. Learn their shape so you recognize them faster than they can hide.

The heisenbug in the denominator. Your SLI intermittently reads healthy during a real outage, and you can't reproduce it. The cause: your valid set is contaminated in a traffic dependent way. When a load balancer marks a backend unhealthy, it may stop routing real traffic to it while health check pings continue, so the denominator fills with pings that all "succeed," diluting the real failures into invisibility. The SLI looks better precisely when things are worse. A staff engineer corners this by auditing the valid set ruthlessly (Rung 3): strip health checks, synthetic traffic, and cancelled requests out of the denominator, then watch whether the SLI and the user complaints finally agree. If they do, the bug was the instrument all along.

The scrape gap phantom outage. Every few days you get a total outage page that clears itself in ninety seconds. There was never an outage. The cause: a metrics scrape missed a cycle, the exporter restarted, the network hiccuped, the collector was briefly overloaded, and for that gap the query saw zero events, which your alert expression read as "0% success." A staff engineer corners this by making the query absence aware: distinguish "no data" from "all bad data," require a minimum sample count before an SLI is even evaluated, and alert on stale metrics separately from bad ones. The fix is to teach the alert the difference between the service is broken and I can't see the service.

The slow leak the threshold never catches. The budget is quietly draining and no page ever fires, because at any given minute the error rate looks almost fine, a fixed 2% threshold never trips, yet over a week you're bankrupt. This is exactly the failure the slow burn arm of multi window alerting exists to catch (Rung 8, L08), and if you only built the fast burn arm you're blind to it. A staff engineer corners it by watching budget consumed over a long window, not instantaneous rate, the leak is invisible in the derivative and obvious in the integral.

The clock artifact false breach. The SLO shows a breach that maps to nothing anyone did, no deploy, no traffic spike. The cause is temporal: a rolling window is still carrying the weight of a bad day three weeks ago, or a calendar window mismatched the billing timezone so "the month" starts at a different midnight than finance thinks, or a daylight saving shift moved the window boundary. A staff engineer corners this by reconstructing the window arithmetic explicitly, what exact time range is this number computed over, in what timezone, and what falls inside it?, and by remembering that in a long rolling window, a single bad day lingers for the whole window length by design (Rung 4). The budget "moved" because the clock moved, not the service.

The cardinality time bomb. Your dashboards go slow, then your recording rules fall behind, then your alerts evaluate on stale data and fire late, during the exact incident when you needed them fast. The cause: a label with unbounded values (a user ID, a full URL with query params, a request ID) exploded the metric's series count, and the whole metrics pipeline is drowning. This is a prod only bug that never shows in a quiet staging environment. A staff engineer corners it by treating alert evaluation latency as a first class signal, if your monitoring is slow, that's a reliability bug in the monitoring, and by auditing label cardinality before it detonates, because the incident is not the time to discover your metrics store is on its knees.

The orphaned page at 3 a.m. The alert fires, wakes the right person, and points at a runbook that describes a service reorganized six months ago. The responder does archaeology instead of mitigation while the budget burns. A staff engineer prevents this rather than corners it: treat "alert without a current runbook" as a half finished alert that doesn't ship, and edit runbooks in the calm after each incident so they get smarter every time (Rung 9, L09). When it does happen live, the move is to escalate immediately to someone with the system in their head rather than trusting the stale doc, a wrong but confident runbook is more dangerous than none.

False trails.

Some symptoms in this domain reliably point the whole room at the wrong cause. Knowing them in advance is worth an hour each time.
High CPU / high memory / a hot disk. The most seductive false trail in the discipline. A cause based signal screams for attention during an incident, and it is irresistible to blame it. But if the SLI is fine, high CPU is hurting no one (Rung 7, L07). It becomes a clue only after a symptom confirms user pain. Chasing the resource graph first is how a whole team spends thirty minutes on a red herring while the actual latency regression sits unexamined.
The deploy that "obviously" caused it. The most recent deploy is the reflexive suspect, and often it's right, but not always. Sometimes the change that started the burn was a config change, a feature flag flip, a downstream dependency's deploy, or a data driven tipping point (a table finally got big enough to make a query slow) that correlates with your deploy only by chance. Confirm the causal link with the timeline and a slice, don't assume it from recency.
"The users are wrong, the graph is green." When users complain and every graph is green, the overwhelming temptation is to trust the instrument you built and dismiss the users. This is backwards. A green graph is not proof of health; it's proof of where you happen to be looking. The discrepancy almost always means your vantage point is wrong (Rung 3), you're measuring at the load balancer and missing the CDN, the network, or the client. Trust the users; suspect your instruments.
The alert name. An alert called "DatabaseDown" fires and everyone stampedes toward the database. But the alert name is just a string someone typed; it reflects what the author guessed, not what's true. Read the actual condition and the actual SLI, not the label. Alerts routed by name instead of by consequence lie about their own meaning.
The averaged latency that looks fine. Someone pulls up mean latency, sees a comfortable 80 ms, and declares latency innocent, while the p99 is a brutal 4 seconds and that's exactly where the frustrated users live (Rung 3). The mean is the one number guaranteed to hide the tail. Any latency claim made from an average is a false trail by construction.

When to stop debugging.

The hardest staff judgment in this domain is knowing when to stop understanding and start stabilizing. Root cause is seductive; it is also frequently the wrong first thing to chase, because every minute you spend understanding a fast burn incident is budget you're spending, the very resource the whole discipline exists to protect.

The rule of thumb: mitigate on burn rate, root cause on budget remaining. If the burn rate is high, you're spending tens of times too fast, the budget will be gone in minutes, you stop debugging and stabilize immediately. Roll back the suspect deploy, fail over to the healthy region, flip the flag off, shed load. You do the thing most likely to make users stop hurting, even if you don't yet fully understand why it's hurting them. A rollback that fixes the symptom without explaining it is a win in a fast burn, because you've stopped the budget bleed and bought yourself the calm to understand it later. The staff engineer who insists on root cause during a fast burn is spending users' budget to satisfy their own curiosity.

If the burn is slow and the budget is healthy, the calculus flips: you have time, so understand before you act, because a blind mitigation might mask the signal you need or introduce a new problem. Slow burn is where careful diagnosis pays; fast burn is where it costs.

Preserving evidence while you stabilize. The danger of mitigate first is that the rollback destroys the crime scene, the bad version is gone, the leaking process is restarted, and now you can never learn what happened, guaranteeing a repeat. A staff engineer stabilizes and preserves in the same motion: before you kill the bad instance, capture its state (a heap snapshot, the current traces, the log window around the inflection); when you roll back, record the exact version and time so the timeline survives; keep one affected instance quarantined but alive if you safely can, so there's still a patient to examine after the bleeding stops. The mitigation makes users safe; the evidence capture makes the next incident preventable.

The final handoff to the blameless postmortem. Stopping debugging live doesn't mean abandoning the root cause, it means deferring it to the calm, where it belongs. The lessons feed back into the SLIs, the alerts, the runbooks, and the dashboards, so the system gets measurably smarter after every failure instead of just accumulating scar tissue (Rung 9, L09). The mark of a mature reliability practice is not that incidents never happen, it's that the same incident never happens twice, because every mitigate first decision was paired with an evidence trail that made the eventual root cause possible.

See also.
tools.md, the instruments this playbook wields in anger.
concepts.md, the ten rung ladder every move here leans on./incident response/ index.md, the wider discipline of running an incident once the page fires./debugging/ index.md, general systematic debugging technique, of which this is the reliability flavored specialization./sre reliability engineering/ index.md, the broader engineering practice this domain lives inside.


Part 16. Tools.

SLOs, Error Budgets & Alerting: Tools.
The staff engineer's instrument panel for this domain, every tool here exists to answer one question only: is the number moving, how fast, and does a human need to care?

The tools of this discipline are not a pile of dashboards. They are a chain that runs from raw event to woken human, and each link answers a different question. If you can name which link you're standing on, you already know which instrument to reach for. This page is that map, plus the honest limits of each tool, because the fastest way to look foolish in an incident is to trust an instrument past the edge of what it can actually see.

Everything below assumes the vocabulary from concepts.md: the SLI is the measurement, the SLO is the target, the error budget is the gap you're allowed to spend, and burn rate is the speed you're spending it. If those words aren't reflexes yet, start there.

The toolbox at a glance.

Core tools, deeply.

The time series metrics store, where the SLI actually lives.

What it is. A database built for numbers over time: counters that only go up (total requests, failed requests), and histograms that bucket observations (request durations). Your SLI is not a stored field somewhere, it's a query you run against these counters: good events divided by valid events over the window. A latency SLO is a query against a duration histogram asking "what fraction of observations fell under the threshold bucket."

How a staff engineer actually uses it. The tutorial teaches you to graph a metric. The staff move is to treat the metric store as the single source of truth for the ratio, and to be ruthless about what counts as "valid." You spend your real effort not on the graph but on the label surgery underneath it, excluding health check paths, excluding client cancelled requests, splitting by the user journey that actually matters, because a beautiful availability graph that quietly includes load balancer pings is lying to you in both directions (Rung 3, L03). You also insist that latency SLIs come off histograms as percentiles, never as a stored average, because the mean is the one number guaranteed to hide the suffering tail.

One power move. Precompute the SLI and the burn rate as recording rules, a cheap, always fresh derived series updated on a fixed interval. Now your dashboard and your alert read the same precomputed number instead of two hand written queries that drift apart. The subtle failure this kills: a dashboard says "budget fine" while the alert says "burning fast," because someone edited one query and not the other. Make them read one source.

Its blind spot. The metric store knows the rate of badness but almost nothing about why. It can tell you 4% of requests failed; it cannot tell you which deploy, which shard, which downstream. It also can't see anything you didn't instrument, a whole failure class that emits no metric is simply invisible here, and looks exactly like health.

The alerting engine, the thing that decides to wake a human.

What it is. The component that continuously evaluates alert conditions against the metric store and, when one holds, routes a notification, page, ticket, or Slack, to the right destination with the right urgency.

How a staff engineer actually uses it. Not as a place to catch every anomaly, but as a place to enforce the four property test from Rung 7 (L07): every rule that pages must be urgent, actionable, judgment requiring, and tied to real user impact. Everything else is a ticket route or a dashboard panel, not a page. The staff engineer treats the alert config as a curated, shrinking set, the instinct is to delete and merge, not add. They also wire multi window, multi burn rate rules here (Rung 8, L08): a fast burn rule on a short window for the catastrophic spike, a slow burn rule on a long window for the quiet leak, with the short window used to confirm before paging so you get speed without crying wolf.

One power move. Route by consequence, not by severity label. A symptom that's burning budget fast pages a human; the same underlying cause, when the SLI is still fine, routes to a ticket queue for daylight. The engine's routing tree, not the alert's name, is where you encode "does this deserve to ruin someone's sleep."

Its blind spot. The alerting engine only knows what its rules ask about. It cannot tell you about the failure mode nobody wrote a rule for, and it will page confidently on a metric that itself broke (a scrape gap can read as zero traffic, which can read as either perfect health or total outage depending on your query). It has no idea whether the human it woke could actually do anything.

The SLO / budget burn dashboard, the daily instrument.

What it is. The one screen that shows, per SLO: current SLI, budget remaining as a countable quantity and as a percentage, and the burn rate trend. Built top down (Rung 9, L09): user facing health at the top, likely causes one layer down.

How a staff engineer actually uses it. As a decision surface, not a wall of art. The question it must answer in three seconds is "are users in trouble, and is the budget draining?" A staff engineer prunes it hard, if a panel doesn't change a decision, it's noise that hides the panel that does. They also use budget remaining as the permission signal from Rung 5/6: full budget means ship the risky migration; near empty means the policy's freeze tier is close (L06).

One power move. Put the error budget policy tier right on the dashboard, a literal "HEALTHY / LOW / FROZEN" state derived from budget remaining. Now the policy isn't a document nobody reads; it's a live status everyone sees, and the freeze conversation is settled by the screen instead of by whoever's loudest in the incident.

Its blind spot. A dashboard shows you what you already thought to plot. Its very cleanliness can breed false calm: the metrics look green because the broken thing isn't on the board. Treat a too quiet dashboard during a user complaint as a signal that your instrumentation has a hole, not that the users are wrong.

Distributed tracing, the localizer.

What it is. Per request breadcrumbs stitched across services, so one slow or failing request shows you exactly where its time and its error went, which hop, which dependency, which retry storm.

How a staff engineer actually uses it. Strictly as a diagnosis tool downstream of a symptom, never as an alert source. The metric store tells you "p99 latency blew past the SLO"; tracing tells you "because the auth service's call to the token cache went from 5 ms to 900 ms." The staff instinct is to sample deliberately, keep enough of the slow and failing traces (tail based sampling) that the interesting ones survive, rather than uniformly sampling and losing exactly the rare pathology you needed.

One power move. Correlate the trace with the burn: when a fast burn alert fires, pivot straight from the burning SLI into the traces for the failing events in that window. The alert gives you the "when and how bad"; the trace gives you the "where," and the two together collapse most of the diagnostic search in one jump.

Its blind spot. Tracing shows the path of requests that made it into the system. It's weak on things that never became a request, DNS failures, TLS handshake deaths, connections dropped at the edge, and on failures below your instrumentation. If sampling threw away the trace you needed, it's simply not there.

The runbook, the tool that makes a page survivable.

What it is. A short document attached to a specific alert: what this alert means, how to confirm real user impact, the first few diagnostic steps, the known mitigations, and the exact escalation trigger (Rung 9, L09).

How a staff engineer actually uses it. They treat "alert without a runbook" as a half finished alert and refuse to ship it. The runbook is written for the responder's worst moment, jolted awake, low context, so it opens with confirm impact (is this real?) before any deep diagnosis, and it lists mitigations that stabilize before they explain root cause. The best runbooks are edited in the calm after each incident, folding in what the postmortem learned, so the document gets smarter every time it's used.

One power move. Link the runbook from the alert payload itself, so the responder lands on it with one tap instead of hunting a wiki at 3 a.m. The friction you remove there is measured in minutes of budget burned.

Its blind spot. A runbook is only as current as its last edit. A stale runbook is worse than none, it sends a half awake responder confidently down a path that no longer exists. It also can't cover the novel failure; runbooks handle the known, and the genuinely new incident is exactly the one where judgment (not the doc) has to carry.

Choosing under pressure.

"A page just fired, where do I look first?"
Open the SLO/budget dashboard, not the logs. Confirm real user impact and read the burn rate: this tells you whether you're in a fast burn emergency or a slow leak, which sets your entire tempo. Only once impact is confirmed do you drop to the cause layer. Reaching for logs first is how you spend fifteen minutes diagnosing something that wasn't hurting anyone.

"Users are complaining but every graph is green."
Trust the users; suspect your instruments. Reach for real user monitoring and synthetic probes, the discrepancy almost always means your vantage point is wrong (you're measuring at the load balancer and missing the network, the CDN, or the client). The green graph isn't proof of health; it's proof of where you happen to be looking.

"The SLI blew its threshold, now localize it."
Go metric store becomes tracing becomes logs, in that order, halving the search each step. The metric store says how bad and since when; tracing says which hop; logs say which exact request and why. Skipping straight to logs means grepping a haystack you haven't yet narrowed.

"Is this even page worthy, or am I about to add noise?"
Run it through the four property test in the alerting engine's design, not your gut: urgent, actionable, human judgment, real user impact. If it fails any one, it's a ticket or a dashboard panel, routing it to the pager just trains the next responder to swipe away the page that will matter (Rung 7, L07).

Setup that pays rent.

The staff move is that the incident is not the time to add logging. Every instrument below has to exist before the number moves, or it's useless exactly when you need it. Configure these in the calm:
Instrument the SLI at the right vantage point first. Decide deliberately where you measure, load balancer, service, or real browser, knowing what each hides, and get the good/valid label surgery right before you ever set a target. An SLI you bolt on mid incident measures the incident, not the baseline.
Precompute the SLI and burn rate as recording rules. So the dashboard and the alert read one number, and so the query is fast enough to alert on. Doing this live during a spike, on a slow raw query, is how alerts arrive late.
Ship every alert with a linked runbook and a routing decision. No page without a runbook; no rule without an explicit page vs ticket route. The rule you add "temporarily, we'll document it later" becomes the 3 a.m. mystery.
Wire the budget policy tier onto the dashboard. So "are we frozen?" is a glance, not a debate held during the outage it should have prevented (L06).
Turn on tracing with tail based sampling ahead of time. You cannot retroactively trace an incident that already happened. Keep the slow and failing traces by policy, so the pathological request is still there when you go looking.
Add synthetic probes to low traffic critical paths. With little organic traffic, your SLI is statistically blind between real requests; a probe gives you a heartbeat so a total outage doesn't hide inside "no data."
Confirm alert delivery actually works. Test that a fired page reaches a phone. The cruelest failure mode in this whole domain is a perfect alert that no one ever received.

See also.
debug.md, the debugging playbook that uses these instruments in anger.
concepts.md, the ten rung ladder these tools serve./sre reliability engineering/ index.md, the broader discipline this domain lives inside./incident response/ index.md, what happens after the page, in depth./opentelemetry/ index.md, the instrumentation layer feeding your SLIs and traces.


Part 17. Dictionary.

SLOs, Error Budgets & Alerting, What To Do When the Numbers Move, Dictionary.

Every term used across the ten lessons of this guide, defined in plain English, roughly alphabetical.
Actionable alert: An alert that, when it fires, tells the on call engineer exactly what decision to make right now. If the only rational response is "wait and see," the alert is not actionable and should be demoted to a ticket or silenced.
Alert audit: A periodic review of every alert in a system to ask whether each one is still urgent, actionable, and distinct. Audits prune duplicate, flapping, or permanently ignored alerts before they erode on call trust.
Alert fatigue: The state where an engineer receives so many low signal pages that they begin ignoring or silencing alerts rather than investigating them. Alert fatigue is the single biggest enemy of a responsive on call culture.
Allowed failure: The complement of the SLO target, the fraction of events that can be bad before the objective is violated. If the SLO is 99.9%, allowed failure is 0.1% of valid events over the window.
Availability SLI: An SLI that measures the proportion of requests (or time intervals) during which the service returned a successful response, typically defined as HTTP 2xx or equivalent non error status.
Blameless postmortem: A structured written review of an incident that focuses on what happened and why the system allowed it, not on which person made a mistake. Blameless culture is a prerequisite for honest incident data.
Budget consumption: The fraction of the error budget that has been spent so far within the current window. Consumption is calculated as actual bad events divided by allowed bad events; 100% consumption means the SLO is at the edge of violation.
Budget remaining: The inverse of consumption, the fraction of allowed failure not yet spent. A high budget remaining signals permission to take risk; a low budget remaining signals it is time to slow down or stabilize.
Budget tier (healthy / low / exhausted): The three bands in a typical error budget policy. Healthy: normal operations and feature work proceed. Low: teams slow risky changes and conduct a review. Exhausted: a feature freeze or mandatory reliability sprint is triggered.
Burn rate: The speed at which the error budget is being consumed relative to the rate that would exactly exhaust it by end of window. A burn rate of 1 means you are on track to spend exactly 100% by the window's end; a burn rate of 10 means you will exhaust it ten times faster than that.
Burn rate multiplier: The numeric factor applied to the background consumption rate to define "fast" versus "slow" burn. Choosing the right multiplier is a tradeoff: a high multiplier catches only acute outages; a low multiplier catches slow bleeds but may fire on noise.
Calendar window: An SLO measurement window aligned to a fixed calendar period, typically a calendar month. Calendar windows are easy to report to the business but reset abruptly, which can mask chronic issues that span the boundary.
Cause based alert: An alert that fires when a known internal indicator changes, CPU spikes, a queue depth rises, a dependency times out. Cause based alerts are useful for diagnosis but should not be the primary page trigger, because a cause may not yet be affecting users.
Correctness SLI: An SLI that measures whether responses are semantically right, not merely syntactically successful. A search service that always returns HTTP 200 but returns garbage results has poor correctness; correctness SLIs are often harder to instrument than availability SLIs.
Dashboard that answers questions: A dashboard designed around the specific questions an engineer asks during an incident, "Are users affected?", "Which region?", "Is it getting worse?", rather than a collection of all available metrics. Questions first design cuts time to diagnosis.
Detection time: The elapsed time between the start of a reliability degradation and the moment an alert fires. Reducing detection time is one of the two levers (alongside time to mitigate) that shrinks the user impact of an incident.
Dev versus ops conflict: The organizational tension between developers who want to ship features quickly and operations teams who want to protect stability. An error budget policy resolves this conflict by making reliability a shared, quantified constraint rather than a political negotiation.
Durability SLI: An SLI that measures the probability that data written to a storage system can still be read back correctly after a given time period. Durability is typically expressed over very long windows and is relevant for databases, object stores, and backup systems.
Error budget: The total quantity of allowed failure derived from the SLO target over the measurement window. If a service handles one million requests per month and the SLO is 99.9%, the error budget is one thousand bad requests, no more.
Error budget policy: A written, pre approved document that specifies what actions are mandatory at each budget tier. A policy converts the budget from a number to a governance instrument with real consequences for feature velocity.
Escalation path: The sequence of contacts that are notified if the primary on call engineer does not acknowledge or resolve an incident within a defined time. A clear escalation path prevents incidents from stalling when the first responder is unavailable.
Escape hatch: A clause in an error budget policy that allows a team to proceed with a risky action even when the budget is low or exhausted, provided specific conditions are met, for example, a time sensitive security patch. Without a formal escape hatch, teams bypass policies informally, which is worse.
False alarm rate: The proportion of pages that fire without a real user facing problem. A high false alarm rate is the primary driver of alert fatigue; burn rate alerting is specifically designed to reduce it compared to fixed threshold alerting.
Failover: The act of shifting traffic or workload from a failing component to a healthy replica or backup, typically automated. Failover is a mitigation strategy; it addresses the symptom (users are affected) without necessarily fixing the underlying cause.
Fast burn alert: An alert that fires when the burn rate is very high over a short window, typically minutes to a couple of hours. Fast burn alerts catch acute outages quickly but produce more false positives during brief transient spikes.
Feature freeze: A period during which no new features or risky changes are deployed to a service, usually triggered by an exhausted error budget or a critical incident in progress. A feature freeze is the most visible and consequential consequence in a typical error budget policy.
Fixed threshold alert: An alert that fires when a metric crosses an absolute value, for example, error rate above 5%. Fixed thresholds do not adapt to traffic variation and tend to produce both false positives at high traffic and missed detections at low traffic.
Follow the sun: An on call model in which responsibility rotates between teams in different geographic time zones so that engineers are only on call during their local waking hours. Follow the sun reduces burnout but requires thorough handoff documentation.
Freshness SLI: An SLI that measures how recently data in a read path was updated. Stale data that is technically accessible can be just as harmful to users as data that is unavailable; freshness SLIs capture this class of failure.
Good events: The subset of valid events during a measurement window that met the success criteria, requests that returned successfully, within the latency threshold, with correct data. The ratio of good events to valid events is the SLI value.
Health check exclusion: A rule that removes synthetic or internal health probe traffic from SLI calculations. Including health checks in the valid events denominator can artificially inflate the SLI, hiding real user facing degradation.
Latency SLI: An SLI that measures the distribution of response times for a service, typically expressed as a percentile, for example, the fraction of requests completed under 300 ms at the 99th percentile. A latency SLI tracks slowness as a distinct reliability dimension separate from errors.
Long tail: The portion of a latency distribution far from the median, users in the 99th or 99.9th percentile who experience significantly worse response times than average. Optimizing only for mean latency leaves long tail users systematically underserved.
Mean vs percentile: Mean (average) latency is heavily influenced by the majority of fast requests and can obscure slow outliers. Percentile based latency (p99, p99.9) directly expresses the experience of the slowest N% of users and is a more honest reliability signal.
Measured baseline: The actual historical SLI value observed before an SLO target is set. Setting an SLO far above the measured baseline is aspirational but immediately burns the error budget; starting near the baseline and improving incrementally is more sustainable.
Measurement vantage point: The location and method from which SLI data is collected, client side real user monitoring, a load balancer, an application server, or an external synthetic probe. Different vantage points see different failure modes; the vantage point should be as close to the user's experience as feasible.
Measurement window: The time period over which SLI data is aggregated to produce an SLO compliance verdict. Common choices are 28 days (four weeks), 30 days (calendar month), or a rolling 30 day window.
Mitigation: Any action taken to reduce or stop user impact during an incident, without necessarily identifying the root cause. Mitigation is the first priority during an active incident; root cause analysis comes after users are no longer affected.
Multi window multi burn rate alerting: An alerting strategy that evaluates burn rate over at least two time windows simultaneously, typically a short window (one hour) and a longer window (six hours), and requires both to exceed thresholds before paging. This structure catches spikes without over alerting on transient noise, and catches slow leaks that a short window alone would miss.
Number of nines: Informal shorthand for the number of 9 digits in an availability target. "Four nines" means 99.99% availability. Each additional nine roughly divides the allowed downtime by ten and substantially increases the engineering cost to achieve it.
On call rotation: The schedule that determines which engineer is the primary responder to pages at any given time. A healthy rotation distributes burden fairly, ensures adequate rest between shifts, and does not rely on a single person indefinitely.
Page: A high urgency alert delivered immediately, by phone call, SMS, or push notification, that requires a human to respond within minutes. Pages are reserved for situations where user impact is happening right now and human judgment is needed.
Per shift page cap: A target or hard limit on the number of pages an on call engineer should receive during a single shift. Exceeding the cap is a signal that alert configuration needs remediation, not that engineers need to work harder.
Percentile (p99, p99.9): A statistical measure expressing the value below which a given percentage of observations fall. p99 latency is the latency value below which 99% of requests fall; 1% of requests are slower than this value. The higher the percentile, the more it characterizes the worst case user experience.
Policy owner: The person or role accountable for ensuring the error budget policy is followed, updated, and enforced. Without a named owner, policies drift and are selectively ignored.
Real user monitoring (RUM): Collecting performance and error data from actual user clients, browsers, mobile apps, rather than from the server side. RUM captures the full end to end experience including network variability and client side failures that server metrics miss.
Reliability: The probability that a system will perform its intended function correctly over a defined period under stated conditions. In SRE practice, reliability is a continuous ratio, not a binary up/down state, and is always scoped to a specific user population and interaction type.
Reliability as a product feature: The framing that treats reliability, expressed as an SLO, as a product decision with a cost and a benefit, comparable to any other feature. This framing gives product managers and engineers a common language for making explicit tradeoffs between stability and velocity.
Reliability program: The organizational system that selects which services get SLOs, defines how they are measured and enforced, and connects SLO health to engineering decisions. A mature reliability program covers scoping, measurement, budgeting, on call, and postmortem practice as an integrated whole.
Rollback: Reverting a recent deployment to the previously known good version. Rollback is typically the fastest mitigation for a reliability regression caused by a code change, and should be the default first response before root cause investigation.
Rolling window: An SLO measurement window that continuously advances, for example, always the last 28 days from right now. Rolling windows provide a stable, always current view of compliance but can feel less intuitive to report to stakeholders than calendar months.
Runbook: A written document associated with a specific alert or failure mode that tells the on call engineer step by step what to check, what decisions to make, and how to escalate. A good runbook reduces mean time to mitigate by removing the need to reason from first principles under stress.
Service Level Agreement (SLA): A contract between a service provider and a customer that defines what happens, credits, penalties, remediation, if the service falls below a specified reliability level. The SLA target is typically set below the SLO target, providing a buffer so that internal SLO violations do not automatically trigger contractual consequences.
Service Level Indicator (SLI): A carefully defined quantitative measure of a specific dimension of service behavior, expressed as a ratio of good events to valid events. The SLI is the raw measurement; the SLO is the target applied to it.
Service Level Objective (SLO): The internal reliability target for an SLI over a measurement window, for example, "99.9% of requests must complete successfully over a rolling 28 day window." The SLO is an engineering commitment, not a customer contract.
Service scoping (SLO eligibility): The process of deciding which services deserve formal SLOs and which do not. Not every internal service warrants the overhead of SLO measurement; scoping prioritizes user facing services and critical internal dependencies.
Slow burn alert: An alert that fires when the burn rate is moderate but sustained over a longer window, typically several hours to a day. Slow burn alerts catch silent degradations that would exhaust the budget before end of window even though no single moment looks alarming.
SLO target: The numeric threshold set for an SLI that defines success, for example, 99.9% or 300 ms at p99. The target is a deliberate choice, not a technical maximum, and should be informed by the measured baseline and user expectations.
Symptom based alert: An alert that fires when a user facing metric degrades, error rate rises, latency worsens, throughput drops. Symptom based alerts are the correct trigger for pages because they directly reflect user impact, regardless of which internal component caused it.
Throughput SLI: An SLI that measures the rate at which a service successfully processes requests or data volume. A throughput SLI matters when users expect sustained capacity, a streaming pipeline or a batch processing system, not just individual request success.
Ticket vs page: The routing decision for an alert: a ticket queues work for the next business day or sprint, while a page demands immediate human response. Most alert audit work involves reclassifying inappropriately paged conditions as tickets.
Top down dashboard: A dashboard organized from the highest level user facing health indicator down through layers, region, service, component, so the engineer starts with "are users affected?" and drills only as deep as necessary. The opposite is a bottom up dashboard that shows infrastructure metrics without a clear link to user experience.
Uptime: Colloquial measure of the fraction of time a service was reachable, typically expressed as a percentage. Uptime is a coarse proxy for reliability; it does not capture partial degradation, latency problems, or correctness failures, and should be replaced by SLI based measurement wherever precision matters.
User facing vs internal dependency: The distinction between services that end users interact with directly (user facing) and services that exist only to support other services (internal dependencies). SLO targets for internal dependencies are often derived from the SLO of the user facing service that depends on them.
Valid events: The full set of requests or interactions counted in the denominator of an SLI calculation, all events that should have succeeded, including both good and bad ones. Defining what counts as valid (and what is excluded, such as health checks or intentional test traffic) is one of the most important and often underspecified parts of writing an SLI.
Velocity vs reliability tradeoff: The fundamental tension between deploying new features quickly (which introduces risk) and maintaining a stable service (which requires slowing change). The error budget makes this tradeoff explicit and quantitative: remaining budget is permission to move fast; an exhausted budget is a signal to stop and stabilize.
