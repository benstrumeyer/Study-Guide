# Problem Reasoning: Tools

> The instrument panel for thinking through an ambiguous problem — the concrete artifacts (restatements, ledgers, tags, trees, option tables, effect chains, falsifiable hypotheses, stop-rules) a staff engineer reaches for to convert a vague ask into a framed, decided problem.

The "tools" of this domain are not CLIs. Nobody profiles a request with `perf`. The instruments here are small written artifacts and named moves — the restatement you say back, the two lists you scribble before designing, the three-line option table you force onto the whiteboard, the "and then what?" you ask twice more than feels natural. What makes them *tools* rather than platitudes is that each one answers a specific diagnostic question, each has a moment it is the right reach and moments it is the wrong one, and each has a blind spot it structurally cannot see. A staff engineer doesn't run all ten on every problem — that's the paralysis this ladder warns against on its top rung. They pattern-match the *symptom* to the *instrument*, spend it, and move on. This page is the panel: what each instrument reads, how to actually hold it, its one power move, and what it will never show you.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|------|--------------------------|----------------------|
| **The restatement** | "Are we even looking at the same problem?" | The instant a request arrives, before any solving |
| **The clarifying question (as statement-plus-default)** | "Is there a missing fact that forks my whole approach?" | When a gap could send you down a completely different path |
| **The assumption ledger** | "What am I quietly treating as true without checking?" | Before designing anything; when something feels too easy |
| **The constraint list (hard/soft, real/imported)** | "What must the answer satisfy, and which limits did I invent?" | Before designing; when the problem feels 'impossible' |
| **The fact/inference/guess tag** | "How do I actually *know* each thing I'm reasoning on?" | When a belief has become load-bearing; before a big commit |
| **The decomposition tree** | "Where does this problem naturally split, and what's riskiest?" | When the problem is too big to hold in your head at once |
| **The first-principles teardown** | "Is this constraint fundamental, or just how we've always done it?" | When analogy keeps not-quite-fitting; novel or high-stakes |
| **The option table (incl. do-nothing)** | "Is my chosen path better than the alternatives?" | Before committing to the first solution that came to mind |
| **The "and then what?" chain** | "What ripples does this change send downstream?" | Before shipping any change that touches other systems/people |
| **The falsifiable hypothesis + cheap experiment** | "Which of my beliefs could be wrong, and how do I test it now?" | When a load-bearing belief is unverified and betting on it is expensive |
| **The stop-rule** | "Do I know enough to act, or am I polishing?" | When each new pass of analysis feels less valuable than the last |

## Core tools, deeply

### The restatement — playing the ask back in plain language

**What it is.** You take the compressed request — "make the export faster" — and say back what you believe is actually wanted: "So you need the nightly report to finish before 6am business open, because right now it spills into the workday — is that it?" Thirty seconds, out loud or in a Slack line.

**How a staff engineer actually uses it.** The tutorial version treats restatement as politeness. The staff version treats it as *the cheapest interface test you will ever run*. A staff engineer restates not to be agreeable but to force the asker to react to a concrete reading, because a person will correct a wrong restatement even when they couldn't articulate the right one unprompted. They deliberately restate in terms of the *outcome wanted* ("finish before 6am") rather than the *mechanism asked for* ("make it faster"), because that reframing is where scope silently expands or collapses — sometimes the honest restatement reveals the export doesn't need to be faster at all, it needs to start earlier.

**One power move.** Restate it *wrong on purpose, slightly*, in the direction you suspect is over-scoped. "Sounds like you want every export across all tenants to be real-time?" An over-broad restatement provokes the asker to draw the real boundary for you — "no, god, just the finance one" — handing you the true scope faster than any careful question would.

**Blind spot.** Restatement confirms you understand *what the asker thinks they want*. It cannot tell you whether the asker is right about their own need — they may have already mis-diagnosed their problem, and a perfect restatement of a wrong premise still points you at the wrong target. It secures alignment, not correctness.

### The clarifying question — but only for the forks

**What it is.** A single question asked *before* you walk down a path, reserved for the gaps where the missing fact would change the whole approach. Phrased as statement-plus-default so work isn't blocked: "I'm going to assume the data here is trusted and skip re-validation — flag me if that's wrong."

**How a staff engineer actually uses it.** The discipline is triage, and the staff move is knowing which gaps *aren't* worth a question. A junior asks about everything (and reads as unable to reason independently) or asks about nothing (and builds the wrong thing). A staff engineer sorts every possible question into "forks the approach — ask now," "I can resolve this myself with a five-minute check," and "doesn't matter until later — defer." Only the fork-questions get spent, and they're spent as *statements with a stated default* so the asker can either confirm silently or interrupt — the question and your working assumption travel in one breath.

**One power move.** Batch the fork-questions and attach each to the decision it gates: "Two things that change the design: (a) if exports can exceed memory I'll stream instead of buffer; (b) if tenants share a queue I need per-tenant fairness. Defaulting to streaming + shared until told otherwise." Now the asker sees the *cost* of each answer, which is what makes them actually answer instead of shrugging.

**Blind spot.** It only surfaces the gaps *you already noticed*. The clarifying question is a flashlight, not a floodlight — it illuminates the fork you're standing at, never the fork two miles down the road you haven't imagined yet. The unknown-unknown is invisible to it.

### The assumption ledger and the constraint list — the two lists before design

**What they are.** Two scribbled lists you make *before* designing. The ledger: every thing your approach is quietly resting on, each written as a checkable statement ("the input is always sorted," "this runs once a day," "the network here is reliable"). The constraint list: every boundary the answer must live inside (budget, latency, scale, backward-compat, blast radius), each tagged **hard** (violate it and the solution is invalid) or **soft** (a preference you'd trade under pressure).

**How a staff engineer actually uses them.** The assumption ledger's value is that it converts silent landmines into visible, checkable claims — an unstated assumption fails silently and the failure surfaces far from its cause, so the whole game is *making the assumption say its name out loud*. On the constraint list, the staff-specific move is interrogating the *provenance* of each constraint: "is this real, or did I import it?" Most problems that feel impossible are only impossible under some constraint nobody actually required — "reports have always been nightly" is a convention wearing a law's clothes. A staff engineer circles every constraint they *suspect they imported* and pressure-tests it against the asker before letting it shape the design.

**One power move.** For the single most load-bearing assumption in the ledger, write next to it *what breaks if it's false* and *how you'd find out cheaply*. That one annotation turns the ledger from documentation into a targeting system — it tells you exactly where to point the cheap experiment (below).

**Blind spot.** The ledger only holds assumptions you were self-aware enough to write down; the most dangerous assumptions are the ones so deep you don't experience them as assumptions at all ("of course the clock moves forward"). And a hard/soft label is a *judgment*, not a fact — mislabel a soft constraint as hard and you box yourself in exactly as badly as the novice who treats all constraints as rigid.

### The fact / inference / guess tag — auditing your own confidence

**What it is.** You take your current understanding and put each belief on its own line, tagged **[fact]** (you verified it — read the log, ran the query, measured it), **[inference]** (a reasonable conclusion from facts that could still be wrong), or **[guess]** (an unchecked placeholder).

**How a staff engineer actually uses it.** The failure this tool exists to catch is *the quiet promotion*: an inference gets repeated in three standups and a Slack thread, sheds its "probably," and starts being spoken as fact — now the whole team is reasoning on top of an unverified claim that feels solid only because everyone keeps saying it. A staff engineer runs this tag not mainly on their own notes but on *the team's shared narrative* during an investigation, listening for the sentence everyone treats as established that nobody actually checked. The reflex is the question "how do I *know* this — did I see it, or did I conclude it?" applied to whichever belief the current plan most depends on.

**One power move.** Find the load-bearing **[inference]** — the one the most is built on — and trace it to its source out loud. Nine times out of ten the source is another inference, not an observation, and you've just found the exact spot to aim your next measurement. Chasing a belief back to its origin is how you convert "we all assume X" into "nobody has actually confirmed X."

**Blind spot.** The tag audits the *epistemics* of a belief, not its *importance*. You can have a perfectly-labeled ledger of facts and still be reasoning about the wrong problem entirely — it tells you how sure you should be, never whether you're being sure about the thing that matters.

### The decomposition tree — carving at the joints

**What it is.** Breaking a too-big problem into parts each small enough to reason about clearly, that recombine into the whole without gaps. For each part you note whether it's **independent** (solvable in any order) or **coupled** (its answer constrains another's), and you mark the single **riskiest / least-understood** part.

**How a staff engineer actually uses it.** The amateur decomposes by whatever comes to mind first; the staff move is carving *at the joints* — along the natural seams where the problem actually separates (by stage: parse → transform → write; by component; by case: happy path vs each failure mode; by responsibility). The decisive discipline is sequencing by *risk, not by ease*: attack the riskiest part first, because if the hard part is going to sink the approach you want to learn that on day one, not after you've lovingly polished three easy parts and committed the architecture around them. A good decomposition surfaces the hard part early and isolates it; a bad one buries it where you only hit it at the end.

**One power move.** After decomposing, hunt specifically for the *coupling you almost missed* — the two parts you filed as independent that secretly share a constraint. Missing a coupling is how you solve two parts beautifully and discover at integration that they're mutually incompatible. Naming the hidden coupling early is worth more than solving any single part.

**Blind spot.** A clean decomposition can be a *clean decomposition of the wrong problem*. The tree says nothing about whether the whole was framed right — it faithfully shatters whatever you hand it, including a mis-framed ask, into tidy pieces that lead you confidently in the wrong direction.

### The first-principles teardown — fundamental vs convention

**What it is.** Stripping a problem back to what is actually, fundamentally true — real requirements, physical/logical limits, genuine costs — and rebuilding from there, instead of reasoning by analogy to the nearest familiar pattern. The core operation is sorting every constraint the obvious answer assumes into **fundamental** (a law of nature or hard logic — speed of light in the fiber, comparison-sort lower bound, no strong-consistency-and-full-availability under a partition) or **convention** (a choice someone made and someone could un-choose — "we always do it synchronously").

**How a staff engineer actually uses it.** They do *not* reason from scratch about everything — that's arrogance and paralysis. Analogy is the correct default; it's fast and usually right. The staff skill is *noticing when analogy is importing an irrelevant solution wholesale* — when the familiar pattern keeps not-quite-fitting — and spending the expensive teardown precisely there, where novelty or stakes earn it. The payoff lives in the dissolved conventions: the surprising solution is almost always hiding behind a constraint everyone treated as a law but was only a habit.

**One power move.** Take the constraint that makes the obvious solution *necessary* and ask "who chose this, and what would we do if they hadn't?" If the answer is "nobody chose it, physics did," you've confirmed the wall is real and saved yourself a doomed detour. If the answer is "it's been that way since 2019," you may have just found the whole solution.

**Blind spot.** First-principles reasoning is expensive and seductive — it can talk you into re-deriving a wheel that the industry already perfected, discarding hard-won conventional wisdom as "mere convention." It tells you a constraint is changeable; it does not tell you that changing it is worth the cost.

### The option table — refusing to evaluate the first idea alone

**What it is.** At least two or three *genuinely different* approaches, plus the **do-nothing** option (leave it as-is, or solve a deliberately smaller version), each with its strongest one-line case and its main trade-off, stated in the option's *own best terms*.

**How a staff engineer actually uses it.** The trap this defuses is that the first solution to arrive is concrete and present, and the mind immediately starts defending it — evaluated in isolation, "is this good?" almost always answers yes. The real question is "is this *better than the alternatives*?", unanswerable without alternatives on the table. The staff discipline is *steelmanning the options you won't pick* — giving each its strongest form, not a strawman built to lose — so the comparison is honest, and always seating do-nothing at the table as a legitimate choice with real costs and benefits. An engineer who only ever generates one path isn't deciding, they're pattern-matching and calling it a decision; the quality of any decision is capped by the quality of the option set it chose from.

**One power move.** Write the *strongest* case for do-nothing every single time, as if you had to defend it to the person most annoyed by the status quo. Half the time the exercise reveals the problem isn't ripe yet and the elaborate build was premature; the other half it sharpens exactly what the intervention must beat to be worth its cost.

**Blind spot.** The table can only compare the options you generated — it makes the *chosen* option look justified relative to its neighbors while staying silent about the better approach nobody put on the board. A confident, well-reasoned comparison across three mediocre options is still a mediocre decision wearing a rigor costume.

### The "and then what?" chain — tracing second- and third-order effects

**What it is.** Starting from a change's intended first-order effect and asking "and then what?" repeatedly, following the ripples into downstream systems, the people who use it, the incentives it quietly creates, and the same system a year later under more load and data. You're hunting for the recurring shapes: the **moved bottleneck** (speed up one stage, the queue just piles up at the next), the **optimization that breaks at scale** (elegant at a thousand records, catastrophic at ten million), the **gamed metric** (reward closed tickets, get tickets closed without fixes), the **incentive ripple** (ease one team's life by silently worsening another's).

**How a staff engineer actually uses it.** Junior reasoning stops at the first-order effect — the thing you intended — and ships. Experienced judgment is largely the trained habit of running the change forward one or two steps *past* where it feels natural to stop, and *naming a plausible way your own fix creates a new, worse problem elsewhere*. Not to be paralyzed by it — to choose with eyes open, either preventing the second-order harm or accepting it deliberately. The staff engineer treats "this optimization is clearly good" as a prompt to ask where the pain *moves to*, because pain relocated is not pain removed.

**One power move.** Point the chain at your own proposal, not the status quo — assume your change ships and works exactly as intended, then ask what a mildly adversarial user or a growth curve does with it over the next two quarters. The failure mode you find in your *own* success is the one nobody else is looking for.

**Blind spot.** Ripple-tracing can spiral into infinite what-ifs — every effect has effects, and you can "and then what?" yourself into never shipping anything. It flags plausible downstream consequences; it cannot tell you which are likely enough to be worth pricing in. Depth of tracing must be matched to stakes, or it becomes its own paralysis.

### The falsifiable hypothesis + cheap experiment — resolving the load-bearing uncertainty

**What it is.** Converting a vague belief into a claim specific enough that some observable result *could prove it wrong* — "the p95 latency is dominated by the database call, not the serialization" (measurable, and the measurement can come back the other way), versus "the system is slow" (unfalsifiable). Then sizing the *cheapest* test that would *most* reduce the uncertainty: a back-of-envelope calc, a five-minute timing spike, a single production probe, a throwaway prototype.

**How a staff engineer actually uses it.** Two habits separate this from junior benchmarking. First, they deliberately seek the evidence that would *disconfirm* their favored theory rather than the comfortable evidence that confirms it — because confirmation is cheap and proves little, while one disconfirming result saves a wrong bet. Second, they aim the experiment at the *riskiest part surfaced during decomposition* and the *load-bearing inference from the fact/inference/guess tag* — not at whatever is easiest to measure. The most valuable experiment in engineering is the one that kills a bad idea early and cheap, before it consumes a sprint; the second most is the one that earns the confidence to commit hard to the right idea.

**One power move.** Before running it, write down *what result would make you abandon the belief* — the specific number or observation that means you were wrong. If you can't name one, the belief is unfalsifiable and no experiment will settle it; you've just caught yourself dressing faith as analysis before spending a day on it.

**Blind spot.** An experiment answers exactly the question you posed, under the conditions you posed it — a spike that "proves" the design works at 1,000 records is silent about 10 million, and a probe in staging is silent about production's real traffic mix. Cheap experiments buy local certainty and can lend false global confidence if you forget the conditions you tested under.

### The stop-rule — knowing when you know enough

**What it is.** The explicit judgment that residual uncertainty is now small enough — or cheap enough to correct if wrong — that the right move is to *act*. Concretely: the sentence "I have enough to act because ___," which names the residual uncertainty you're consciously accepting.

**How a staff engineer actually uses it.** Every lower tool can be over-applied — you can restate forever, decompose into infinite parts, generate endless options, demand one more experiment — and past a point the analysis costs more than the uncertainty it removes. The master move is recognizing the *point of sufficient information* and knowing that more reasoning past it isn't diligence, it's paralysis wearing diligence as a costume. The governing dial is *match the depth of reasoning to the stakes and the reversibility*: think cheaply and act fast on reversible, low-stakes calls; reason hard and gather more on irreversible, high-stakes ones. A one-way door with a big blast radius earns another day of analysis; a two-way door you can walk back in an hour does not.

**One power move.** Before adding one more analysis pass, ask "if this next check comes back either way, does my decision actually change?" If the answer is no, the check is theater — you already know enough, and you're gathering evidence to feel safe rather than to decide. Stop and act.

**Blind spot.** The stop-rule is a judgment call with no ground truth at decision time — you only learn whether you stopped too early (acted on a wrong premise) or too late (paralysis, missed the window) *after* the fact. It's the one tool that can't be verified in the moment it's used, which is exactly why it sits at the top of the ladder and depends on the calibration every rung below it built.

## Choosing under pressure — which tool first

**"A request just landed and everyone's already debating solutions."** Restatement first, always. Do not let the group solve before you've confirmed the group agrees on the problem. Say the outcome back in plain language, deliberately slightly over-scoped, and let the asker draw the real boundary. Only once the restatement holds do you spend anything else. Skipping this is the single most expensive mistake in the domain — solving, beautifully, a problem nobody had.

**"The problem is too big and the room is spinning in circles."** Decomposition tree. Get it onto a surface — carve at the joints (stage, component, case, responsibility), tag independent vs coupled, and publicly mark the riskiest part. The act of naming the pieces stops the spin, and pointing everyone at the riskiest piece first is how you avoid discovering the fatal flaw after three sprints of easy wins.

**"Someone is about to commit hard to the first idea that sounded good."** Option table with do-nothing seated. Force at least two genuinely different alternatives plus the baseline, steelman each, and make the chosen path *win* against real competition rather than against silence. If it can't beat a steelmanned do-nothing, that's the finding.

**"We're arguing in a loop because a key belief is unverified."** Fact/inference/guess tag, then the cheapest experiment. Identify the sentence everyone treats as fact that's actually an unchecked inference, name the result that would prove it wrong, and spend five minutes measuring it. One disconfirming probe ends a debate that another hour of opinion never will.

## Setup that pays rent — instrument before you need it

The incident is not the time to invent your reasoning process; the staff move is to have the instruments pre-loaded so that under pressure you reach for a habit, not a blank page.

- **Keep a running assumption ledger for any system you own, not just for the current problem.** The assumptions that sink you are the ones so old nobody remembers making them. A standing list — updated whenever "wait, we assumed *what*?" gets said — means that when something breaks, you already have the checklist of quiet premises to test, instead of reconstructing them from scratch mid-fire.

- **Write the hard-vs-soft constraint split into the design doc, before the design.** Deciding under pressure which constraints are truly hard invites motivated reasoning — whatever's convenient gets relabeled soft. Committing the split *while calm*, in writing, and marking which constraints you suspect you imported, gives future-you a pre-registered honest baseline to argue against when the pressure arrives.

- **Normalize fact/inference/guess tagging in your team's written channels *before* an incident, not during one.** If your standups and threads routinely mark a claim as "[inference — unconfirmed]" on ordinary days, then during a real fire the shared narrative already carries its own epistemic labels and the quiet-promotion failure can't take hold. A team that only starts tagging confidence mid-incident has already let three inferences harden into "facts."

- **Pre-write the do-nothing baseline for recurring decisions.** For the classes of proposal you see often (rewrite this service? add a queue here? adopt this tool?), keep the honest cost of *doing nothing* documented, so every new proposal is automatically compared against a real baseline instead of against an implicit "obviously we should build something."

- **Decide your stakes-and-reversibility rule of thumb ahead of time.** Agree, while nobody's stressed, on what counts as a one-way door (irreversible, big blast radius — earns deep analysis) versus a two-way door (cheaply reversible — act fast, learn from the result). Having the dial calibrated in advance is what lets you *stop* reasoning at the right moment when the real decision is in front of you, instead of over-analyzing a reversible call or under-analyzing an irreversible one.

## See also

- [Concepts ladder — the ten rungs in order](./concepts.md)
- [Debugging your own reasoning](./debug.md)
- [Decision-making — where this guide hands off once the problem is framed](../decision-making/_index.md)
- [Systems thinking — the discipline behind second- and third-order effects](../systems-thinking/_index.md)
- [Staff-level thinking — matching depth of reasoning to stakes and leverage](../staff-level-thinking/_index.md)
