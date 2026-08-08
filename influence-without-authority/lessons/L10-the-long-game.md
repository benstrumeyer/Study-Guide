# The Long Game
> The highest form of influence is invisible: people make your call when you're not in the room, for their own reasons — and it keeps happening after you leave.

**Tier:** 10/10 - Quiet Architect | **Lesson handle:** `the-long-game`

## Intuition

Every rung below this one was about winning a decision: fund the credibility account (rung 2), map the stakeholders (rung 3), write the doc (rung 4), pre-wire the room (rung 5), build the artifact (rung 6), dissent and commit (rung 7), align the teams (rung 8), borrow the sponsor (rung 9). All of it is campaign machinery — you point it at a decision, you run the campaign, the decision lands.

Rung 10 asks a different question: **what if you didn't have to run the campaign?**

Watch the most senior, most quietly effective engineer in any healthy org. They attend fewer decision meetings than you'd expect. They write fewer urgent docs. And yet the org keeps making the calls they would have made — teams pick the boring technology, write the rollback plan, run the load test before the launch — without the engineer being anywhere near the decision. When you ask a mid-level engineer *why* they did it that way, they don't say "because Priya said so." They say "because that's obviously how you do it," and then they give you Priya's reasoning, in their own words, believing it's theirs. It **is** theirs now. That's the point.

This is the difference between influence as a series of transactions and influence as *installed capacity*. Transactional influence wins decisions one at a time and costs you a campaign each time: attention, credibility, political capital, calendar. Installed influence changes the defaults — the reasoning people reach for, the paths that are cheapest to walk, the sentences that count as "how we do things here" — so that the decisions win themselves. Transactions are withdrawals and deposits against the rung-2 account; installation is buying the bank.

Four mechanisms do the installing, and this lesson covers each:

1. **Teach the reasoning, not the conclusion** — so people can reconstruct your call in situations you never anticipated.
2. **Make glue work visible and valued** (Tanya Reilly's "Being Glue") — because the connective work that makes orgs coherent is the substrate of long-game influence, and it dies in the dark.
3. **Standards and paved roads** — encode your judgment into defaults, templates, and golden paths, so following your reasoning is the laziest available option.
4. **Deliberate spend** — hold your credibility for the few decisions that actually matter, and absorb the ones you lose so gracefully that losing raises your standing.

One warning before we start. The long game is only available to people who finished the short game. If you skipped the rungs and arrive here with an unfunded account and no track record of campaigns won, "playing the long game" degrades into its impostor: hanging around, having opinions, mentoring nobody in particular, and calling your lack of wins "patience." The long game is a *reinvestment strategy* for influence you already earned. It is not a substitute for earning it.

## What's actually happening

### From decisions to defaults

Here's the underlying model. Every org runs on a stack of decision-making layers:

| Layer | What it is | Who touches it | How long it lasts |
|---|---|---|---|
| **Individual decisions** | "Should *this* service use *this* queue?" | Whoever's in the room | Until the next reorg or migration |
| **Precedents** | "Last time we faced this, we chose X and it worked" | Anyone who remembers | A few years, fading |
| **Reasoning patterns** | "When we face this *shape* of problem, here's how we think about it" | Everyone who was taught | As long as the people who hold them stay and teach others |
| **Defaults & paved roads** | Templates, scaffolds, checklists, golden paths — the thing that happens if nobody decides anything | Everyone, mostly unconsciously | As long as the artifact is maintained |
| **Culture** | "Just how we do things here" — enforced by everyone, owned by no one | The whole org | Longest of all; survives departures |

Rungs 1–9 operate on the top layer. Rung 10 operates on the bottom three. The deeper the layer, the slower it is to change, the less credit you get per change — and the more total behavior each change moves. A won design review changes one decision. A reasoning pattern you taught to eight engineers changes every decision those eight engineers make, and everyone *they* teach. A paved road changes every decision nobody bothered to make at all — which is most of them, because most technical "decisions" in an org are defaults nobody examined.

Will Larson circles this in *Staff Engineer*: staff engineers create impact less by making individual heroic calls and more by shaping the context other engineers decide inside — setting technical direction, editing the org's engineering approach, being the person whose past work makes today's right answer obvious. The staff engineer's product is not decisions; it's *decision-making quality at scale*.

### Mechanism 1: Teach the reasoning, not the conclusion

The failure mode first. A senior engineer reviews a design and says: "Don't use a distributed lock here. Use a single-writer queue." The author complies. The senior engineer has influenced exactly one decision, and worse — they've taught the author a *rule* ("distributed locks bad?") that will misfire the next time the situation is slightly different. Conclusions don't generalize. Six months later the same author avoids a distributed lock in the one case where it was the right tool, cites the senior engineer as the reason, and now the senior engineer's influence is actively producing wrong answers in rooms they're not in.

Now the long-game version of the same review: "Walk me through what happens when the lock holder dies mid-operation. ... Right — so now you need fencing, and lease renewal, and you've rebuilt half a consensus protocol. The question I always ask first is: *can this problem be restructured so only one process ever wants to write?* If yes, single-writer beats coordination almost every time. If it truly can't — and sometimes it can't — then you take the lock and you pay the fencing tax knowingly. Which world is this?"

Same conclusion, probably. Radically different install. The author now carries a *question* ("can this be restructured to single-writer?") and a *tradeoff frame* ("coordination has a tax; pay it knowingly or restructure to avoid it") that will produce correct answers in a hundred situations the teacher never sees — including, crucially, situations where the correct answer is the opposite of this one. That's the test of taught reasoning versus a taught conclusion: **taught reasoning can output answers the teacher never gave.**

Operationally, teaching reasoning looks like:

- **Narrate your decision process out loud, especially the dead ends.** "My first instinct was X; here's the check that killed it" is worth ten clean conclusions, because it teaches the *checks*.
- **Ask the question instead of stating the answer** when time permits. Socratic review is slower per decision and enormously faster per engineer.
- **Write down the frames, not just the verdicts.** An ADR that says "we chose Postgres" installs a precedent. An ADR that says "we chose Postgres *because* we weight operational familiarity above theoretical scaling until we've measured a real limit — here's the measurement that would change this" installs a reasoning pattern plus its own expiry condition.
- **Let people watch you be wrong.** When your framework misfires in public and you update it in public — "huh, my single-writer heuristic breaks here because the restructure costs more than the fencing tax; adjusting" — you teach the most important meta-lesson: the frames are instruments, not scripture. Disciples repeat you; engineers you actually taught will one day correctly overrule you. The second group is the goal.

There's a humbling accounting attached: taught reasoning **stops being attributed to you**, usually within months. People genuinely forget where the question came from; it just feels like how they think. If you need the credit, teaching will starve you. The long game requires making peace with anonymous influence — which is exactly why rung 10 sits above rung 9's borrowed authority: down there, names carry the weight; up here, the weight is carried by ideas that shed their names.

### Mechanism 2: Glue work — made visible, made valued

Tanya Reilly's talk-turned-essay **"Being Glue"** names the category: the work that makes teams and projects actually function but produces no feature you can point at. Updating the roadmap so it's true. Noticing two teams are about to build the same thing and introducing them. Writing down what was decided in the meeting. Onboarding the new person. Unblocking the stuck junior. Reviewing the doc nobody else will read carefully. Reilly's core observations, faithfully rendered: this work is *vital* — someone has to do it or the project quietly fails — and it is *systematically under-rewarded*, because promotion systems evaluate legible technical output, and glue work is neither legible nor, on paper, technical. Her sharpest warning is aimed at the person *doing* the glue: if you do glue work in a role and org that doesn't value it, it can quietly consume your technical growth and stall your career while everyone around you gets promoted on the features you made possible. Her advice is not "stop gluing" — it's *make the work visible, make sure it's valued, and make sure it's recognized as leadership when done at a senior level; if your org won't value it, do less of it or go somewhere that will.*

Why does this sit in the rung-10 lesson? Two reasons, one for you and one for the org.

**For you:** glue work is the substrate of every mechanism in this guide. The person who takes the notes shapes the record (rung 4). The person who introduces the two teams is pre-wired into both (rungs 5, 8). The person who onboards every new engineer has taught the reasoning to the whole incoming cohort (mechanism 1, industrialized). Glue positions are influence positions — *if* they're visible. Invisible glue is influence donated anonymously to whoever does get the credit.

**For the org — and this is the senior move:** at rung 10 your job is no longer just to make *your own* glue visible. It's to make glue work *legible and valued as a category*, so the org stops strip-mining its most conscientious people. Concretely:

- **Name it when you see it.** In the retro, in the promo packet you're asked to review, in calibration: "The reason this launch didn't slip is that Dana reconciled the three teams' schedules every week. That's the highest-leverage engineering on this project and it should be evaluated as such."
- **Put it in the artifact trail.** If the doc of record credits "the team," the glue vanished. Design docs, postmortems, and launch reports should name coordination work the way they name code.
- **Do visible glue yourself, senior-titled.** When a staff engineer conspicuously takes the notes, writes the migration guide, or spends a week unblocking another team, it reprices the work. Reilly's point about seniority cuts this way too: the same work reads as "leadership" with a senior title attached — so attach yours to it deliberately, and say out loud that it's engineering.
- **Protect the junior gluers.** If a mid-level engineer is drowning in glue, the rung-10 move is not "thanks, keep going" — it's routing them back toward promotable work and either absorbing the glue at a title that can afford it or getting it recognized in their evaluation. That intervention buys you an ally for a decade, and more importantly, it's just correct.

The long-game payoff: an org where glue is visible and valued coordinates cheaply, and orgs that coordinate cheaply are the only ones where cross-team influence (rung 8) compounds instead of resetting every quarter.

### Mechanism 3: Standards and paved roads — judgment, encoded

Rung 6 taught that artifacts beat opinions in a single argument. The rung-10 extension: **defaults beat artifacts across a thousand arguments you'll never attend.**

A paved road (the term popularized by Netflix's engineering culture; "golden path" is Spotify's spelling of the same idea) is the officially supported, tooled, documented way to do a common thing — spin up a service, add a queue, run a migration, launch behind a flag. Its influence mechanics are beautiful because they're *consent-based coercion-free*: nobody is forbidden from going off-road; the road is simply so much cheaper that going off-road becomes a deliberate, justifiable act instead of an accident. You've inverted the burden of argument. Before the paved road, doing it right required a campaign per team. After, doing it *wrong* requires a campaign — and you're not even the one who has to fight it; the road fights it for you, forever, while you sleep. It's rung 4's "doc that argues while you sleep," compiled into infrastructure.

The same logic applies to lighter-weight encodings, in ascending order of force:

1. **Templates** — the design-doc template with a "what would change our mind?" section installs rung 4's honesty in every doc anyone writes.
2. **Checklists** — the launch checklist with "rollback rehearsed?" installs your production paranoia into launches you never hear about.
3. **Scaffolds & generators** — the service generator that ships with metrics, tracing, and a runbook stub makes your operational standards the zero-effort outcome.
4. **Review gates & standards docs** — heaviest, use sparingly: an actual "you must" carries enforcement cost and resentment risk that the lighter rungs don't.

Three disciplines keep encoded judgment from rotting into bureaucracy:

- **Encode reasoning with the rule.** Every standard should carry its *why* and its *expiry condition* ("this exists because of incident #4312; revisit if we ever move off shared tenancy"). A rule without a why becomes cargo cult in about two staffing generations, and cargo cult is your influence decaying into noise that people rightly resent.
- **Keep the road paved.** An unmaintained golden path is worse than none — it teaches the org that official ways are traps, which poisons the *next* paved road too. If you're not prepared to maintain the default (or hand it to a team that will), don't install it.
- **Leave the off-road exit honest.** The moment "the paved road" becomes "the mandatory road" without an appeals path, you've traded influence for authority — and this whole guide exists because that trade caps out fast. The correct posture: "the road is free; leaving it costs a one-pager explaining why." That one-pager requirement is itself a reasoning-teaching device.

```mermaid
flowchart TD
    A[You hold a piece of judgment<br/>the org keeps needing] --> B{How often does the<br/>decision recur?}
    B -- Once or rarely --> C[Just win the decision<br/>rungs 4-9: doc, pre-wire, artifact]
    B -- Constantly --> D{Can the right answer<br/>be made the cheap answer?}
    D -- Yes --> E[Encode it: template, checklist,<br/>scaffold, paved road]
    D -- No, needs live judgment --> F[Teach the reasoning:<br/>reviews, pairing, narrated decisions]
    E --> G[Attach the WHY + expiry condition<br/>and commit to maintenance]
    F --> H[Test: can they produce answers<br/>you never gave them?]
    G --> I[Influence now runs without you]
    H --> I
```

**The rung-10 routing decision: recurring judgment gets encoded into defaults or taught as reasoning — campaigns are reserved for decisions that don't recur.**

(One honest caveat on the diagram: most real judgment goes through *both* branches — you teach the reasoning to the people who'll maintain the paved road.)

### Mechanism 4: Spend deliberately — and lose beautifully

By rung 10 your credibility account (rung 2) is fat, which introduces a temptation that didn't exist on the way up: you can now win arguments you shouldn't enter. Your opinion carries enough weight that offering it on everything means *deciding* everything — which trains the org to route every decision through you (you become the bottleneck), starves other engineers of the decisions they'd grow on, and dilutes your signal: if you fight for everything, nobody can tell what you actually care about.

The discipline is a portfolio rule: **most decisions in your blast radius should be decided without you, some should get your taught reasoning, and only a few — the irreversible, the compounding, the safety-critical — get the full campaign.** Larson's *Staff Engineer* material on picking your battles and on staying aligned with authority points the same direction: senior influence is defined as much by what you conspicuously *don't* contest as by what you do. When you wave through a decision you'd have made differently — "I'd have picked B, but A is defensible and it's your call; here's the one risk to watch" — you are making a deposit in *their* account and marking your real red lines as rare, and therefore serious. The engineer who fights once a quarter is heard; the one who fights daily is weather.

And then there's the loss. Rung 7 covered disagree-and-commit as a per-decision protocol. Rung 10 covers what a *visible, graceful* loss does over years. When you dissent hard, get overruled, commit completely, make the chosen path succeed to the best of your ability, and — this is the part almost nobody does — **publicly update when the decision turns out better than you predicted**, something counterintuitive happens to your standing: it goes *up*. Everyone watched. They learned that your dissent is real (you actually fought), your commitment is real (you actually built it), and your intellectual honesty is real (you actually said "I was wrong about the failure I predicted"). The next time you dissent, that history is your amplifier. An absorbed overruling is a deposit that can exceed a won argument — because winning proves you were right once, while losing well proves you're *safe to overrule*, and people extend enormous influence to those who are safe to overrule. It means saying yes to you is never a trap.

The dark twin, for contrast: the senior engineer who was overruled three years ago and still salts it into retros ("well, as we know, *I* wanted the other architecture"). Every repetition converts a routine loss into compounding evidence that this person keeps score — so colleagues stop opposing them openly and start routing around them silently. Which is influence decay with extra steps.

> **Common misconception:** *The long game means being patient and nice and waiting your turn — avoid conflict, plant seeds, and eventually the org comes around.* No. Passivity is not a strategy; it's the absence of one. Every mechanism in this rung is active: teaching is deliberate repetition of reasoning at every opportunity; glue visibility is naming under-credited work in rooms where that's mildly uncomfortable; paved roads are built, argued for, and maintained; deliberate spend includes *actually fighting* the few campaigns that matter, hard, with every tool from rungs 4–9. The "long" in the long game refers to when the returns arrive — not to how long you wait before doing anything.

### The endgame: "just how we do things here"

Trace the full arc of a single piece of judgment. Year one: you win a contested design review arguing that every service needs a documented rollback path — full campaign, rungs 4 through 8. Year two: you put a "Rollback plan" section in the design template and a rehearsal step in the launch checklist, each with a one-line *why* citing the incident that taught you. You narrate the reasoning in every review you attend: "what's the undo?" Year three: engineers you've never met are asking "what's the undo?" in reviews you're not in, because the template asks, the checklist asks, and the three engineers you taught now run reviews of their own. Year five: you've changed companies. The template survives. New hires are taught "we always design the rollback first" by people who don't know your name, and when one asks why, the answer is: *that's just how we do things here* — and, because you encoded the why, someone can still dig up the incident and the reasoning and check whether it still applies.

That last clause matters. Influence that outlives you is only a *good* thing if it carries its reasoning and its expiry conditions with it. Nameless rules rot into ritual; nameless *reasoning* keeps working. The Quiet Architect's legacy test isn't "do they still do what I said" — it's "can they still reconstruct why, and would they correctly stop when the why stops being true?"

That's the whole game, and it's why this rung is the last one. The org chart never gave you anything. You deposited, mapped, wrote, pre-wired, built, dissented, aligned, borrowed — and then you taught it all away, paved it into the floor, and left something behind that makes better decisions than any single meeting you ever won.

## The workflow (copy this)

A quarterly cadence — the long game runs on quarters and years, not sprints.

**1. Inventory your recurring judgment (30 min, once a quarter).**
List the last ~10 times someone sought your opinion or you intervened in a decision. Mark each: *one-off* or *recurring shape*. Recurring shapes are your encoding backlog.

**2. Route each recurring shape (the diagram above).**
- Mechanical enough to encode? → template / checklist / scaffold / paved road. Schedule the build like real work, because it is.
- Needs live judgment? → pick 2–3 engineers who keep hitting this shape and teach the *frame*: pair on the next occurrence, narrate your checks, then have *them* handle the one after while you watch.

**3. For every encoding you ship: attach the why and the expiry.**
One line each: "Exists because ___. Revisit if ___." Put your name on the doc history and nowhere else.

**4. Run the teaching test (ongoing).**
When someone you've taught faces a novel variant, resist answering. Ask what they'd do. If they produce a good answer *you wouldn't have given*, the install worked. If they parrot your old conclusions, you taught verdicts, not frames — go back to narrating dead ends.

**5. Make one piece of glue visible per month — preferably someone else's.**
In a retro, a review, a promo discussion: name the coordination work and its impact, specifically. ("The launch held because Dana reconciled three teams' schedules weekly.") If you did glue yourself, log it in the artifact trail matter-of-factly — evidence, not claims (rung 2's test).

**6. Audit your spend (quarterly).**
Count the decisions you contested last quarter. If it's more than a handful, you're over-spending: pick the ones you'd wave through next time and rehearse the wave-through sentence ("defensible, your call, here's the one risk to watch"). If you contested *nothing* for two straight quarters, check you're not coasting on installed influence while the org drifts — quiet is a strategy only when the defaults are still right.

**7. When you lose one that mattered: run the rung-7 protocol, then the rung-10 extension.**
Commit fully, make it succeed, and put a reminder three months out: publicly compare the outcome to your prediction. If you were wrong, say so in the same forum where you dissented. Bank the deposit.

**8. Once a year: run the departure test.**
Ask: *if I left tomorrow, which of my judgment survives?* Whatever only lives in your head and your meeting attendance is your next year's encoding and teaching backlog.

## Produce the artifact

Build your **Succession Map** — one page, private, revisited quarterly. Three columns:

| My recurring judgment | Where it lives today | Where it should live |
|---|---|---|
| "Design the rollback first" | Me, in every review I attend | Design template section + taught to Dana & Marcus |
| "Restructure to single-writer before reaching for locks" | Me | Taught frame — pair with the platform trio on the next three occurrences |
| "Cross-team schedules reconciled weekly during launches" | Dana does it, invisibly | Named in launch retro + launch-lead checklist item |
| "Boring-tech default; exceptions need a one-pager" | Tribal memory of two old fights | Standards doc with why + expiry conditions |

Then pick **one row per quarter** and move it right. Done criteria for a row: the judgment fired correctly, in your absence, at least twice — verified by you hearing about it afterward rather than being asked beforehand. When every row you care about is in column three, you have the only kind of authority this guide believes in: the kind that keeps working when you log off.

Also do this now, from the map: mark the **three decisions** in the coming year that genuinely warrant a full campaign (irreversible, compounding, or safety-critical). Everything else on your radar is pre-declared wave-through or teach-through. Write the three down. That's your spend budget.

## Pitfalls

- **Playing the long game with an empty account.** Teaching, standards, and "strategic patience" without a track record is just seniority cosplay. The long game reinvests rung 2–9 capital; it can't create it.
- **Teaching conclusions and calling it teaching reasoning.** If your mentees can't produce an answer you never gave them — or never correctly disagree with you — you've built parrots, and parrots misfire the moment context shifts.
- **Hoarding attribution.** Needing every installed idea to stay stamped with your name caps its spread. Ideas travel farthest unsigned. Your name belongs on the doc history and your promo packet, not on the folklore.
- **The unmaintained paved road.** Shipping a golden path and abandoning it teaches the org that official paths are traps — poisoning your *next* one. No maintenance plan, no road.
- **Rules without whys.** Standards that outlive their reasoning become cargo cult, then become resented, then get torn out along with your reputation. Encode the expiry condition or don't encode.
- **Becoming the bottleneck.** If decision quality drops whenever you're on vacation, that's not influence — that's dependency, and it's the opposite of this rung. The metric that matters is how good decisions are *without* you.
- **Glue martyrdom.** Reilly's warning applies to you and to everyone you lead: unvalued invisible glue stalls careers. The rung-10 job is making it visible and valued — or consciously reducing it — never silently absorbing more.
- **Score-keeping old losses.** One relitigated overruling, repeated, converts years of deposits into "routes around you" status. Losses are only assets while they stay absorbed.
- **Waving everything through.** Deliberate spend means *few* fights, not *no* fights. Two silent quarters while the defaults rot is abdication wearing the long game's clothes.

## Terms used

| Term | Meaning | Source |
|---|---|---|
| Long-game influence | Shaping defaults, reasoning, and culture so decisions go your way without per-decision campaigns | This guide's framing; themes throughout Larson, *Staff Engineer* |
| Teach the reasoning, not the conclusion | Installing the frames and checks behind a call so learners generate correct novel answers | Common mentoring principle, stated here operationally |
| Glue work | Vital, promotion-illegible coordination work that makes projects function | Tanya Reilly, "Being Glue" |
| Paved road / golden path | The supported, tooled default way to do a common thing; off-road allowed but costly | Netflix ("paved road") / Spotify ("golden path") engineering cultures |
| Cargo cult | Following a practice's form after its reasoning is lost | Engineering folklore, from Feynman's "cargo cult science" |
| ADR | Architecture Decision Record — a short doc capturing a decision and its why | Common industry practice (Michael Nygard's format); rung 4 |
| Disagree and commit | Dissent fully, then execute the chosen path fully | Industry practice (associated with Intel/Amazon); rung 7 |
| Credibility account | The per-observer ledger of kept commitments that funds influence asks | Rung 2 of this guide |
| Succession Map | This lesson's artifact: recurring judgment inventoried and deliberately moved into people and defaults | This guide |

## Going deeper

- **Tanya Reilly, "Being Glue"** (talk and essay, noidea.dog/glue) — the definitive treatment of glue work; read it twice, once for yourself and once for the people you evaluate.
- **Will Larson, *Staff Engineer: Leadership Beyond the Management Track*** — especially the material on getting things done, setting technical direction, and picking battles; the book this rung's "spend deliberately" discipline leans on.
- **Cohen & Bradford, *Influence Without Authority*** — the exchange model underneath the whole guide; rung 10 is what happens when you've run so many honest exchanges that the org extends you standing credit.
- **Michael Nygard, "Documenting Architecture Decisions"** — the original ADR post; the lightest-weight tool for encoding reasoning with its expiry conditions.
- **Camille Fournier & Tanya Reilly's writing on platform and glue leadership** — for the org-design view of paved roads: *Platform Engineering* territory, where defaults become products with users.
- Revisit **L02 (Credibility Deposits)** after finishing this lesson. The guide is a loop: rung 10's teaching, glue-naming, and graceful losses are themselves deposits — just into other people's accounts and the org's, instead of your own.

## Check yourself

1. What is the test that distinguishes taught *reasoning* from taught *conclusions*, and why do taught conclusions eventually produce wrong answers in your name?
2. Per Tanya Reilly's "Being Glue": what is glue work, what is the career danger for the person doing it, and what is the rung-10 responsibility toward *other people's* glue work?
3. Why can a paved road be more durable influence than a won design review — and what two maintenance disciplines keep it from rotting into cargo cult?
4. Explain why a well-absorbed overruling can deposit *more* credibility than a won argument.
5. Your quarterly audit shows you contested eleven decisions last quarter. What does the deliberate-spend discipline say is happening, and what's the corrective?

<details><summary>Answers</summary>

1. **The test:** can the learner produce a correct answer you never gave them — including correctly reaching the *opposite* of your past conclusion when context differs? Taught conclusions are rules stripped of their conditions; when the situation shifts, the rule misfires, and because the learner attributes it to you, your influence is now generating wrong answers in rooms you're not in.
2. Glue work is the vital but promotion-illegible coordination work — notes, roadmaps kept true, onboarding, connecting teams — that makes projects function. Reilly's warning: done invisibly in an org that doesn't value it, it consumes the doer's technical growth and stalls their career while others get promoted on the output it enabled. The rung-10 responsibility: name it specifically in retros, reviews, and evaluations; put it in the artifact trail; do visible glue at your senior title to reprice the category; and route drowning junior gluers back toward valued work.
3. A design review win changes one decision; a paved road changes every decision nobody consciously makes — the majority — by making the right answer the cheapest answer, and it keeps arguing after you leave. The two disciplines: (a) encode the *why* and an expiry condition with every rule, so it can be correctly retired when its reasons die; (b) actually maintain the road — an abandoned golden path teaches the org that official paths are traps, poisoning future ones.
4. Everyone watched the full sequence: real dissent (you fought), real commitment (you made the winning path succeed), real honesty (you publicly compared outcome to your prediction and admitted error if wrong). This proves you are *safe to overrule* — saying no to you is never a trap and never gets relitigated — and people extend the most durable influence to exactly those colleagues. A won argument only proves you were right once.
5. You're over-spending: fighting that often makes you the org's bottleneck, starves others of growth decisions, and dilutes your signal so nobody can tell which stands are serious. Corrective: pre-declare the few campaign-worthy decisions (irreversible, compounding, safety-critical), and convert the rest to wave-throughs ("defensible, your call, here's the one risk to watch") or teach-throughs.

</details>

## TL;DR

- Rungs 1–9 win decisions one campaign at a time; rung 10 installs your judgment into the org so decisions win themselves.
- Four mechanisms: teach reasoning (not conclusions), make glue work visible and valued, encode judgment into standards and paved roads, and spend credibility only on the few decisions that matter.
- Taught reasoning passes one test: learners produce correct answers you never gave — and can correctly disagree with you.
- Glue work (Tanya Reilly, "Being Glue") is vital and under-rewarded; the senior move is naming and repricing it — yours *and* others' — never silently absorbing it.
- Paved roads make the right answer the lazy answer; every encoded rule must carry its why and its expiry condition, and an unmaintained road is worse than none.
- Wave most decisions through, teach through some, campaign on few; the engineer who fights quarterly is heard, the one who fights daily is weather.
- A gracefully absorbed overruling — full commitment plus a public accuracy check on your own prediction — raises your standing more than most wins: it proves you're safe to overrule.
- Attribution fades; installed reasoning doesn't. If you need the credit, the long game will starve you.
- The endgame test: your call gets made, correctly, in your absence, for reasons people can still reconstruct — "just how we do things here," with the why intact.
- Artifact: the Succession Map — inventory your recurring judgment, move one row per quarter into people and defaults, and budget your three campaigns a year.
