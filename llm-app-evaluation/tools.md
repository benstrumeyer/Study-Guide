# LLM App Evaluation: Tools

> The staff engineer's instrument panel for measuring LLM behavior — the concrete instruments you reach for, what each one actually tells you, and what to wire up before the incident, not during it.

The "tools" of evaluation are rarely a single binary you install. They are instruments of a practice: a golden set, a harness, a scorer, a judge prompt, a slice breakdown, a CI gate, a run-history log. Most teams already have half of them and do not recognize them as tools. This page is the instrument panel — it names each one, tells you the question it answers, and — the part tutorials skip — tells you what it *cannot* tell you. A staff engineer is defined less by which instruments they own than by knowing which one to trust for the question in front of them, and knowing the blind spot of each before it bites.

Everything here assumes the vocabulary from [./concepts.md](./concepts.md). If a term feels thin, that's your cue to go read the rung it came from.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|------|--------------------------|----------------------|
| **The golden set** | "What does 'good' look like across the inputs we actually get?" | Before every scoring decision — it is the substrate everything else runs on (Rung 3) |
| **The eval harness** | "Did this change move the number, up or down?" | Every prompt or model change, before and after (Rung 2) |
| **Deterministic scorers** (exact/normalized match, schema/structural checks, embedding cosine) | "Is this output *correct* or *well-shaped*, cheaply and repeatably?" | Closed-answer tasks, shape gates, and the fast tier of any suite (Rung 5) |
| **LLM-as-judge + rubric** | "Is this open-ended output good, by an explicit written standard?" | Summaries, tone, helpfulness, safety — where no reference answer exists (Rung 6) |
| **Online sampling + guardrail metrics** | "What is production actually doing right now that we never wrote a case for?" | Continuously, in prod, once a feature has real traffic (Rung 7) |
| **The CI regression gate** | "Should this merge be allowed to ship?" | On every PR that touches a prompt, a model, or their inputs (Rung 8) |
| **Run history + slice analysis** | "How did the score move over versions, and *which slice* moved?" | Model swaps, prompt iterations, drift hunts (Rung 9) |
| **The eval strategy doc** | "What are we measuring, why, and what do we deliberately not cover?" | Once per important feature; revisited when the product shifts (Rung 10) |

---

## Core tools, deeply

### The golden set — your ground-truth substrate

**What it is:** a curated collection of real inputs paired with trusted expected outputs (or acceptance criteria), sized to be representative of production traffic — common cases common, rare cases present.

**How a staff engineer actually uses it:** not as a static file checked in once and forgotten. They treat it as a *sampled population*, and they guard the sampling the way a pollster guards theirs. When someone says "the score went up," the first staff instinct is to ask *whether the set still looks like production* — because a golden set drifts out from under you as the product and its users change, and a stale set can show a rising score while real quality falls. They also keep it *stratified*: tagged into slices (language, length, difficulty, feature area) from day one, because a set you cannot slice is a set that can only ever lie to you with averages.

**One power move:** mine the set from production logs weighted by real frequency, then *deliberately over-sample the tail* — the rare, high-stakes inputs — into a separate slice you score but keep out of the headline average. You get a representative number *and* a magnifying glass on the cases where a failure is expensive, without one distribution hiding the other.

**Its blind spot:** a golden set can only measure failure modes someone already imagined and encoded. It is structurally blind to the input nobody thought of — which is exactly the input that causes your next incident. That blindness is not a flaw to fix; it is the reason online evaluation (Rung 7) exists as a complement. Never let a green golden set convince you the feature is safe on inputs the set has never seen.

### The eval harness — your comparison engine

**What it is:** the loop. Inputs in, feature run over each, scorer applied, pass/fail counts out. The humblest tool on this page and the one that makes every other one usable.

**How a staff engineer actually uses it:** they keep the harness ruthlessly boring and stable, because its whole value is *comparability across runs*. The tutorial uses a harness to get a first number; the staff engineer uses it to get *the same number the same way every time*, so that when it moves they can attribute the movement to their change and nothing else. That means pinning what can be pinned (temperature, seed where the provider honors it, prompt version, model version) and recording what cannot, so a mysterious swing can be traced rather than shrugged at.

**One power move:** make the harness emit not just the aggregate but the *per-case diff against the last run* — which specific cases flipped pass→fail and fail→pass. An aggregate that holds steady at "18/20" can hide two cases regressing while two unrelated cases improved. The flip list is where the real signal lives; the headline number is just its sum.

**Its blind spot:** the harness tells you *that* the number moved, never *why* the output is wrong. It is a thermometer, not a diagnosis. And it inherits every weakness of the scorer plugged into it — a harness wrapped around a brittle exact-match scorer will scream about correct paraphrases and stay silent about fluent lies.

### Deterministic scorers — the fast, honest backbone

**What they are:** code, not models. Exact-match (optionally normalized — lowercased, trimmed, depunctuated), structural/schema checks that verify shape rather than content, and embedding **cosine similarity** for "close in meaning." String-overlap metrics like BLEU (Papineni et al., 2002) and ROUGE (Lin, 2004) sit between the two.

**How a staff engineer actually uses them:** as a *layered gate*, cheapest first. Structural check before content check — there is no point asking whether the JSON says the right thing until you know it *is* JSON. Exact/normalized match for anything with one right answer, because it is free, fast, and cannot be argued with. Semantic similarity reserved for the genuinely open-ended, and even then treated as a coarse filter rather than a verdict. The staff move is refusing to reach for an expensive judge when a schema check or a normalized string compare would answer the question — most of a good suite is deterministic, and the LLM-judge tier is small and deliberate.

**One power move:** calibrate every similarity threshold against real human labels *on your own data* before trusting it, and re-check it when the data shifts. "Cosine ≥ 0.85 passes" is not a universal constant — it is a property of your embedding model and your input distribution, and a number you inherited from a blog post is a number that will betray you.

**Its blind spot:** exact-match rejects correct paraphrases (false negatives that erode trust in the suite); semantic similarity rates a *fluent wrong answer* as "close" because it is topically similar (false positives, the dangerous kind); overlap metrics reward wording over meaning. No deterministic scorer understands the output — they measure surface properties that *correlate* with quality until the day they don't.

### LLM-as-judge + rubric — scaled judgment, or laundered bias

**What it is:** a second model prompted with the input, the output, and an explicit **rubric**, returning a score or verdict. Studied systematically by Zheng et al. (2023) in the MT-Bench / Chatbot Arena work.

**How a staff engineer actually uses it:** with open eyes about the documented failure modes and a rubric sharp enough to survive them. They prefer **pairwise comparison** ("is A or B better?") or a concrete pass/fail rubric over a vague "rate 1–10" that no two runs interpret alike. They mitigate **position bias** by swapping A/B order and averaging, stay alert to **verbosity bias** (longer answers rewarded regardless of quality) and **self-preference bias** (a judge favoring its own model family). And critically, they *calibrate* — run the judge against human-labeled examples, measure agreement (e.g. Cohen's kappa), and only then rely on it. An uncalibrated judge is an opinion with a number attached.

**One power move:** when the judge and humans disagree, sharpen the *rubric* before you reach for a bigger judge model. Most judge failures are specification failures — the rubric was vague, so the judge invented its own standard. A crisp, example-anchored rubric buys more agreement than a more expensive grader almost every time.

**Its blind spot:** the judge cannot escape its own training. It shares blind spots with the model it is grading (especially same-family), it can be confidently wrong on domain facts it never learned, and its agreement with you is only as good as your last calibration — which decays as prompts, data, and the judge model itself change underneath you.

### Online sampling + guardrail metrics — the discovery instrument

**What it is:** production telemetry for LLM behavior — sample live outputs, log each with full context (input, prompt version, model version, output, latency, cost), compute cheap **guardrail metrics** across the stream (refusal rate, error rate, output length, schema-valid rate), and route a slice to human review.

**How a staff engineer actually uses it:** as the *only* instrument that can find the failure nobody imagined. Offline suites prove you did not break the known; online sampling discovers the unknown. The staff discipline is spending the scarce resource — reviewer attention — where it pays: over-sample low-confidence and high-stakes outputs rather than reviewing uniformly. And they close the loop: every genuinely-wrong output found in review becomes a new golden-set and regression case, so tomorrow's offline suite covers today's surprise.

**One power move:** alert on *distribution shifts* in the cheap guardrail metrics, not just on individual bad outputs. A refusal rate that quietly climbs from 2% to 9%, or a mean output length that jumps overnight, is often the first visible symptom of an upstream model change, a prompt-injection campaign, or a shift in who your users are — visible days before any single output looks alarming enough to report.

**Its blind spot:** guardrail metrics measure *shape and behavior*, not *correctness*. A feature can be confidently, fluently wrong while every guardrail stays green — valid schema, normal length, no refusal, and the wrong answer inside. Online sampling narrows where to look; it does not tell you the content is right.

### Run history + slice analysis — the drift microscope

**What it is:** every eval run recorded and tagged with its prompt version and model version, so the score becomes a time series, plus the ability to break any run down **per slice** rather than reading only the average.

**How a staff engineer actually uses it:** as the instrument they reach for whenever a model or prompt changes, and *especially* before a **model swap**. They run the candidate against the full suite, diff it against the incumbent, and — the move that separates staff from mid-level — read the diff *per slice*, never at the average. A stable overall average routinely hides one category falling off a cliff while another improves and masks it. The time series also lets them attribute any movement to the exact version that caused it, which is what makes "v7 beat v6 on the golden set" a claim you can defend rather than a vibe.

**One power move:** on any model swap, sort slices by *regression magnitude* and inspect the worst three by hand, regardless of how good the headline number looks. The "obviously better" model is often worse on one specific slice, and the average will happily bury that until a user finds it for you.

**Its blind spot:** history and slices tell you *what* moved and *when*, never *why* the model behaves differently — that still takes a human reading outputs. And slices only exist if you tagged them; a dimension you never labeled (say, a user segment you didn't think to track) is a regression this tool is structurally unable to show you.

### The eval strategy doc — the instrument that governs the others

**What it is:** the one-page statement of what you measure, why each metric maps to a real product harm, what you deliberately do *not* measure, how you defend against overfitting, and who owns the suite.

**How a staff engineer actually uses it:** as the thing that keeps the whole panel honest. Every metric on the panel costs money and attention; the strategy doc is where you justify each one against the harm it guards and cut the ones that are merely easy to measure. It is also where you write down, out loud, the risks your evals *do not* cover — the mark of someone who understands measurement rather than performing it.

**One power move:** for each metric, write the single sentence "if this metric is green and the feature is still bad, how?" If you cannot answer, the metric is decorative. If you can, that sentence *is* your next online-eval or golden-set gap to close.

**Its blind spot:** it is prose, not a measurement — it can be aspirational and wrong. A beautiful strategy doc describing a suite nobody actually runs is worse than no doc, because it manufactures false confidence in a room full of stakeholders.

---

## Choosing under pressure

**"I changed a prompt and need to know if it's safe to ship."** Harness over the golden set first, read the *per-case flip list* not just the aggregate, then check the deterministic slices before any judge run. If the change touches open-ended output, add a calibrated judge pass. Only widen to the full expensive suite if the fast tier looks clean and the blast radius is large.

**"A user reported a bad output we didn't catch."** Go to online logs, not the golden set — the golden set already told you it didn't have this case. Pull the exact input with its full context (prompt version, model version), reproduce it, then *promote it to a permanent regression case* so it can never silently return. That single promoted case is worth more than a dozen invented ones.

**"We have to swap models — ours is being deprecated."** Run history + slice analysis is the tool, and the discipline is *diff per slice against the incumbent before the swap*. Never trust the aggregate. Inspect the worst-regressing slices by hand. Treat a suspiciously-improved overall number as a reason to look harder, not to relax.

**"The eval score is suspiciously perfect."** Reach for the strategy doc and a held-out set, not celebration. A near-perfect score against a fixed suite is a Goodhart smell (Rung 10) — you may have overfit the eval. Rotate in held-out cases and refresh from live traffic before you believe the number.

---

## Setup that pays rent

The staff move is that **the incident is not the time to add logging.** Everything below is configured *before* you need it, because each one is nearly impossible to reconstruct after the fact.

**Log every LLM call with full context, from day one.** Input, rendered prompt, prompt version, model version, output, latency, cost, and a sampling flag. This is the single highest-leverage thing to instrument, because a golden set mined from rich logs is trivial and a golden set mined from logs that only recorded the output is impossible. The regression case you'll desperately want next quarter is being generated in production *right now* — capture enough context to reconstruct it.

**Version your prompts as deliberately as your code.** A prompt change with no version tag is a regression you cannot attribute and a model swap you cannot diff. Make the version a first-class field that rides along in every log line and every eval run, so score-versus-version history exists the moment you want it instead of starting from zero.

**Stratify the golden set into named slices before you need them.** Tag by language, length, difficulty, and feature area at authoring time. Retro-fitting slices onto an untagged set is tedious and error-prone, and the day you need per-slice analysis (a model swap) is the worst day to start tagging.

**Stand up the CI gate green, then let it earn trust.** Wire a small, fast, curated subset into CI with a threshold that currently passes, separating **blocking gates** (a few high-confidence metrics) from **informational dashboards** (everything else). A gate that flaps on sampling variance gets disabled within a week — so tolerate non-determinism with repeats-and-majority or a lower eval-run temperature *before* the flapping teaches your team to ignore red. See [../testing-in-ci/_index.md](../testing-in-ci/_index.md) for the general machinery this rides on.

**Calibrate your judges and thresholds on a schedule, not once.** A cosine threshold and a judge's human-agreement number are both properties of data that shifts. Bank a small human-labeled calibration set and re-check against it when prompts, data, or models change — so the day you lean on a judge in an incident, you already know how far to trust it.

**Write the strategy doc while things are calm.** Naming what you measure, what harm each metric maps to, and what you deliberately don't cover is clear-headed work that is nearly impossible to do well mid-incident. Do it once per important feature and revisit it when the product shifts under you.

---

## See also

- [./debug.md](./debug.md) — the staff-level playbook for when these instruments start lying to you
- [./concepts.md](./concepts.md) — the 10-rung ladder every tool here is anchored to
- [../llm-agent-engineering/_index.md](../llm-agent-engineering/_index.md) — the parent guide; evaluation is its measurement layer (Rung 8)
- [../testing-in-ci/_index.md](../testing-in-ci/_index.md) — the CI machinery the regression gate rides on
- [../testing-strategy/_index.md](../testing-strategy/_index.md) — how offline/online evals fit a broader test strategy
