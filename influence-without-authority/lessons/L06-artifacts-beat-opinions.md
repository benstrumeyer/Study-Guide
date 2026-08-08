# Artifacts Beat Opinions

> When two smart people disagree, the one holding a runnable prototype, a rerunnable benchmark, or a finished migration guide usually stops needing to argue at all.

**Tier:** 6/10 - Artifact Builder | **Lesson handle:** `artifacts-beat-opinions`

## Intuition

Picture two versions of the same design review.

**Version A.** You say: "I think the new serialization format will be faster and the migration won't be that bad." The other senior engineer says: "I think it'll be marginal, and migrations always blow up." Now the room has two opinions from two credible people, and the decision falls to whoever has more status, more stamina, or a louder voice. You've been on the wrong end of that coin flip. Everyone has.

**Version B.** You say: "Here's a branch where I swapped the format for our two hottest endpoints. Here's the benchmark script — it runs against staging with one command, and I'd genuinely like you to run it yourself. p95 dropped 34% on my runs. And here's a two-page migration guide I wrote by actually migrating one real service, including the ugly part where the date fields bit me." The other engineer can still disagree — but now they have to disagree with *measurements and a worked path*, not with you. Usually they don't. Usually they run the benchmark, skim the guide, and say "huh, okay."

That's the whole rung. Opinions collide; artifacts settle. The previous rungs taught you to write persuasively (Rung 4) and pre-wire support (Rung 5). This rung is what you do when words alone can't close the gap: **you replace a contested claim with a checkable object.**

The handle for this rung: *Don't win the argument — make the argument unnecessary.*

There's a deeper mechanism here worth naming. An argument is adversarial by structure: for you to be right, the other person has to be wrong, and people defend positions they've publicly taken. An artifact changes the geometry. You and your skeptic now stand on the same side of the table, both looking at a third thing — a demo, a number, a diff. Their objection stops being "you're wrong" and becomes "this benchmark doesn't cover the write path," which is *useful*, *specific*, and doesn't require anyone to lose face. Will Larson makes a version of this point throughout *Staff Engineer*: being right isn't enough, and the engineers who move organizations spend less time asserting and more time making the correct path obvious and cheap. Cohen & Bradford's exchange model (from *Influence Without Authority*) frames it in currency terms: an artifact is a *gift of reduced risk and reduced effort* — you've pre-paid the cost of finding out, which is a currency almost every stakeholder trades in.

## What's actually happening

### Why opinions deadlock and artifacts don't

When you and a peer disagree about a technical claim, three things make pure discussion expensive:

1. **Symmetric credibility.** At staff level, your opponent is usually also experienced and also right a lot. Nobody in the room can adjudicate between "I've seen this work" and "I've seen this fail" — both are true stories from different pasts.
2. **Untestable claims.** "The migration will be painful" is a prediction about a future nobody has visited. Predictions are cheap to make and impossible to referee.
3. **Identity attachment.** Once a position is voiced in a forum, it belongs to someone. Retreating costs face. (This is why Rung 5 taught you to harvest objections *privately*.)

An artifact attacks all three at once. It converts a prediction into an observation ("the migration *was* two days for service X, here's the diff"), it removes the credibility contest (the benchmark doesn't care who wrote it), and it gives your opponent a face-saving path: they're not conceding to *you*, they're updating on *evidence*. That distinction sounds cosmetic; in real rooms it is everything.

### The artifact family

"Artifact" here means any concrete, inspectable object that carries your argument. The main species, and the dispute each one is built to settle:

| Artifact | Settles the question... | Cost | Trap |
|---|---|---|---|
| **Spike / prototype** | "Is this feasible at all? What does it feel like?" | Hours–days | Gets mistaken for production code; scope creep |
| **Benchmark** | "Is it actually faster / cheaper / smaller?" | Hours–days | Unrepresentative workload; nobody else can run it |
| **Worked example** | "What does the code look like under the new pattern?" | Hours | Cherry-picking the easy case |
| **Migration guide** | "How bad is the transition, really?" | Days (you must migrate something real to write an honest one) | Written from theory instead of from a real migration |
| **Demo** | "Does the whole story hang together end to end?" | Days | Demo-ware smoke and mirrors that erodes credibility when discovered |
| **Paved road / golden path** | "Will people adopt it without being forced?" | Weeks | Building the road before validating anyone wants the destination |

Two design rules cut across every row:

**Rule 1 — Scope the artifact to the contested question only.** A spike is not a small version of the project. It is an experiment aimed at the *single claim people actually disagree about*. If the dispute is "can our auth layer handle the new token format," the spike touches auth and nothing else — no UI, no config system, no error handling beyond what the question needs. Every hour spent on uncontested territory is wasted, and worse, it makes the spike look like a fait accompli ("you already built it, so what's left to decide?"), which triggers exactly the resistance Rung 5 taught you to avoid. Find the crux first; build only the crux.

**Rule 2 — Make it checkable by your opponent, not just visible to them.** A benchmark your skeptic can rerun is a hundred times more persuasive than a chart of your results. The chart says "trust me"; the script says "check me." Include the harness, the dataset (or how to get it), the exact commands, and the environment notes. Invite the skeptic to change the parameters — better yet, ask them *before you run it* what workload would convince them. If they name the workload and you benchmark that workload, the result is theirs as much as yours. This is Rung 5's fingerprints principle applied to evidence: people don't argue with results they helped design.

### Lowering the cost of agreeing with you

There's a second, quieter way artifacts influence, and it matters more over a career than winning any single review: **most people don't choose the best option; they choose the cheapest acceptable one.** If agreeing with you requires a team to learn a new tool, rewrite their build, and take migration risk, they will resist you no matter how right you are — not out of malice, but out of incentives (Rung 3). The artifact response is to eat that cost yourself:

- The **migration guide** turns "figure out how to move" into "follow twelve steps that someone already debugged."
- The **codemod or script** turns twelve steps into one command.
- The **paved road** — templates, scaffolding, CI integration, a working example repo — turns "adopt the new standard" into "the new standard is now the path of least resistance."

This is the industry's "golden path" idea: you don't mandate the good choice, you make the good choice the *lazy* choice. It's also the purest form of the rung's handle. Nobody argues with a default. When the easiest way to start a new service already includes your logging format, your tracing setup, and your deployment pattern, you have stopped persuading people and started shaping the terrain they walk on. (Rung 10 picks this thread up as durable, long-game influence; here it's enough to see that a few days of paving beats a month of evangelizing.)

### When an artifact is overkill

Artifacts are expensive — that's precisely why they're credible ("costly signaling," informally: anyone can have an opinion; only someone serious spends three days building the demo). But the expense means you must ration them. Skip the artifact when:

- **Nobody actually disagrees.** If a 30-minute conversation or a one-pager gets you to yes, building a prototype is procrastination wearing a productivity costume. Test the water cheaply first — that's what Rung 5's 1:1s are for.
- **The dispute isn't empirical.** A benchmark cannot settle "should we optimize for velocity or stability this quarter." That's a values/priorities question; it needs a decider (Rung 8), not data. Building an artifact to win a values dispute just annoys people, because the numbers were never the objection.
- **The decision is too small to matter.** Two days of spike work to win a two-point argument is a loss even when you win.
- **You'd be laundering a done deal.** If leadership has already decided and you're building a demo to relitigate it, you're in Rung 7 territory (disagree-and-commit), and the artifact is hallway relitigation with extra steps.

The discipline: *estimate the cost of being wrong, the cost of the artifact, and the cost of continued argument.* Build only when the artifact is the cheapest of the three paths to a sound decision.

```mermaid
flowchart TD
    A[Technical disagreement persists after 1:1s and the doc] --> B{Is the crux an empirical claim?<br/>faster / feasible / how painful}
    B -- No: values or priorities --> C[Don't build. Name the tradeoff,<br/>get a decider — Rung 8]
    B -- Yes --> D{Is the decision worth<br/>days of your time?}
    D -- No --> E[Concede or timebox to a<br/>30-min conversation]
    D -- Yes --> F{What kind of claim?}
    F -- Can it work at all? --> G[Spike scoped to the<br/>contested question only]
    F -- Is it faster or cheaper? --> H[Benchmark the skeptic<br/>can rerun themselves]
    F -- How bad is the transition? --> I[Migrate one real thing;<br/>write the guide from scars]
    F -- Will anyone adopt it? --> J[Pave the road: template,<br/>codemod, working example]
    G --> K[Ask the skeptic beforehand:<br/>what result would change your mind?]
    H --> K
    I --> K
    J --> K
```

**The decision rule: build an artifact only when the crux is empirical, the stakes justify days of work, and the skeptic has pre-committed to what evidence would move them.**

That last box is the most skipped and most important step. Before you build, ask your skeptic: **"What would you need to see?"** This does three things: it confirms the dispute is actually empirical (if they can't name any evidence that would move them, no artifact will — stop building and go to Rung 7 or 8); it scopes the artifact precisely; and it converts the artifact from your weapon into a *shared experiment*. An artifact built against pre-agreed criteria is nearly impossible to dismiss. An artifact built in secret and unveiled is just an opinion with better production values — and it can feel like an ambush, undoing your Rung 5 work.

## The workflow (copy this)

When a disagreement has survived the doc and the 1:1s, run this sequence:

1. **Isolate the crux.** Write down, in one sentence, the *specific empirical claim* the two sides disagree on. Not "Kafka vs SQS" but "SQS's per-message latency will blow our 200ms budget under our fan-out pattern." If you can't produce that sentence, the dispute isn't empirical yet — go back to the conversation. → *Verify: your skeptic agrees "yes, that's the claim I doubt."*
2. **Get the evidence pre-commitment.** Ask the skeptic directly: "If I show you X under conditions Y, does that settle it?" Negotiate the workload, dataset, or scenario *with them*. Write down the agreed bar (a number, a working flow, a migration under N days). → *Verify: the bar is written where both of you can see it — a thread, a doc comment.*
3. **Timebox and scope ruthlessly.** Give yourself a fixed budget (typically 1–3 days). Build only what the crux requires. Hardcode everything uncontested. Throwaway code is allowed and often correct — say out loud that it's throwaway. → *Verify: every file you touched maps to the crux sentence.*
4. **Make it rerunnable.** Package the artifact so the skeptic can execute it: README with exact commands, pinned versions, seed data, the environment it assumes. For a migration guide: migrate one *real* (not toy) service first, and write the guide from what actually happened, including the failures. → *Verify: a colleague who wasn't involved can run it from the README alone.*
5. **Share results neutrally — including the bad parts.** Report what you found, not what you hoped. If the benchmark shows 34% better reads but 8% worse writes, lead with both. One honestly-reported downside buys more credibility than ten upsides (this is a Rung 2 deposit). → *Verify: your writeup contains at least one result that cuts against your position, if any exist.*
6. **Hand the skeptic the wheel.** Explicitly invite them to rerun, modify parameters, and try to break it. Fold their variations into the results. → *Verify: at least one other person has independently run the artifact before the decision forum.*
7. **Bring the artifact to the forum, pre-socialized.** Per Rung 5, the decision meeting ratifies; it doesn't discover. Link the artifact in the doc (Rung 4) as evidence for the specific claim, with the pre-agreed bar and whether it was met. → *Verify: the meeting spends its time on the remaining open questions, not on relitigating the settled one.*
8. **If the artifact loses, let it lose.** Sometimes the spike shows the skeptic was right. Say so, loudly and fast. "I built it; turns out Priya was right about the write amplification" is one of the highest-yield credibility deposits available to you — it proves your artifacts are experiments, not ammunition, which makes every *future* artifact more convincing. → *Verify: you updated the doc's recommendation, not just the appendix.*

### A realistic scenario, played twice

**Setting:** Dev platform team. **Maya** (staff engineer, you) wants to replace the org's hand-rolled retry logic with a shared resilience library. **Tomas** (senior engineer on Payments, the likely blocker) has been burned by shared libraries before.

**The opinion version — how it usually goes:**

> **Maya:** The shared retry library would eliminate a whole class of incidents. Payments alone had three retry-storm outages this year.
> **Tomas:** And a shared library gives us a whole new class: now your bug is my outage. We tried this with the shared HTTP client in 2023. Never again.
> **Maya:** This one's different — it's just policy configuration, barely any code.
> **Tomas:** That's what they said about the HTTP client.
> **Maya:** The retry storms are costing us real incidents *now*—
> **Tomas:** Which we know how to debug, because we wrote the logic. Look, I get it, but Payments can't take the risk this quarter.

Nobody was wrong. Nobody moved. The forum will now watch two credible seniors trade war stories, and the decision will default to inertia — which means Tomas wins by not losing.

**The artifact version:**

> **Maya:** Before I push on this — what would you actually need to see to consider it? Genuine question, not a setup.
> **Tomas:** Honestly? That adopting it in a real Payments service is small enough to review line-by-line, and that when it misbehaves, the failure is *visible*. The HTTP client thing wasn't that it broke — it's that it broke silently.
> **Maya:** So: a real migration diff small enough to review, plus proof the failure modes are observable. If I show you both on `payment-webhooks`, is that a fair test?
> **Tomas:** ...Yeah. If the diff on webhooks is under a couple hundred lines and I can see a forced failure surface in our dashboards, I'd have to take it seriously.

Maya spends two days. She migrates `payment-webhooks` on a branch — the real service, not a toy — and the diff comes out at 140 lines, mostly deletions. She writes a one-page migration guide *from the scars*: including the gotcha where the library's default backoff conflicted with the webhook provider's rate limits, and how she fixed it. Then she builds a five-minute demo: kill the downstream dependency in staging, watch the library's circuit-breaker state land in the existing Payments Grafana board.

> **Maya:** Here's the branch, the guide, and a staging setup you can break yourself. One thing that cuts against me: the default backoff config was wrong for your webhook provider — it's in the guide, section 3. That's exactly the "your bug is my outage" shape you're worried about, so I want you to see it rather than find it.
> **Tomas:** *(reading section 3)* ...Okay. The fact that you're leading with that is doing more for you than the demo, honestly. Let me rerun the failure drill Tuesday with our oncall.

Tomas reruns it, tweaks the drill, finds one more config sharp-edge, and Maya folds it into the guide with his name on the finding. At the design review, Tomas — the expected blocker — is the one who says "we ran it against Payments; the diff is reviewable and failures are visible." The forum ratifies in fifteen minutes.

Notice what did the work: the *pre-committed bar* (Tomas defined the test), the *real* migration (a toy service would have proven nothing to him), the *rerunnable* failure drill (he broke it himself), and the *honestly-reported downside* (which converted his core fear into a documented, handled case). Maya never rebutted a single one of Tomas's opinions. She made them unnecessary.

> **Common misconception:** "Artifacts beat opinions" means *data always wins* — so if I show up with a benchmark and they still say no, they're being irrational. Wrong twice. First, an artifact only settles the claim it actually tests; skeptics are often correctly rejecting the *generalization* ("your benchmark is real, but our workload isn't your workload"), which is why the evidence bar must be negotiated *before* you build. Second, plenty of disagreements were never empirical to begin with — they're about risk tolerance, priorities, or trust. A benchmark aimed at a values dispute doesn't persuade; it patronizes. The skill isn't "always bring data"; it's *diagnosing which disputes an artifact can settle, and building exactly that artifact, scoped to exactly that crux.*

## Produce the artifact

Do this against a live disagreement in your actual work (or the most recent one you lost). Produce a one-page **Crux Brief** — the planning document you'd write *before* spending artifact hours:

1. **The crux sentence.** One sentence stating the specific empirical claim in dispute. Rewrite it until a skeptic would say "yes, that's what I doubt."
2. **The skeptic's bar.** What evidence would move the real, named skeptic? If you can't ask them directly right now, write your best guess *and* the question you'd use to find out.
3. **Artifact selection.** Which species (spike / benchmark / worked example / migration guide / demo / paved road) matches the crux, and why the others don't.
4. **Scope fence.** Bullet list: what the artifact includes, and — longer list — what it deliberately excludes. Timebox in hours.
5. **Rerunnability plan.** What the skeptic receives so they can check it themselves: commands, data, environment.
6. **The kill criterion.** What result would prove *you* wrong — and the sentence you'll say publicly if it does.
7. **Overkill check.** One honest paragraph: could a conversation settle this instead? If yes, the brief's conclusion should be "don't build," and that's a passing grade.

If you have a real dispute available, spend the timebox and build the thing. The brief plus the artifact plus the skeptic's rerun is the full rung exercised end to end.

## Pitfalls

- **The stealth fait accompli.** Building the whole feature "as a prototype," then unveiling it so the decision feels already made. People correctly read this as pressure, not evidence. Scope to the crux; announce the spike before you start; say "throwaway" out loud.
- **The unrerunnable benchmark.** Results on your laptop, workload chosen by you, harness unshared. This is an opinion wearing a lab coat, and sharp skeptics treat it as such. No harness, no benchmark.
- **Cherry-picked worked examples.** Demonstrating the new pattern on the easiest case in the codebase. Your opponents know where the hard cases live — pick one of *those*, or they'll pick it for you in the meeting.
- **The theoretical migration guide.** A guide written from the docs instead of from an actual migration. It will be missing exactly the sharp edges that make migrations painful, and the first team to follow it will find them, publicly, with your name on the document. Migrate something real first; the guide is a trip report, not a brochure.
- **Burying the bad result.** The benchmark shows a regression in one dimension and you lead with the wins. When someone finds it — someone always finds it — every artifact you produce afterward gets the skeptical read. One suppressed downside can cost you the entire Rung 2 account.
- **Winning the artifact, losing the room.** Wielding a benchmark as a public gotcha against the person who doubted you. You settled one decision and taught every future skeptic to fight your evidence instead of engaging it. The artifact is a shared experiment; frame it that way even when — especially when — it vindicates you completely.
- **Artifact as procrastination.** Three days of spike work because building is more comfortable than a hard conversation with a stakeholder. If nobody disagrees on an empirical crux, the artifact is avoidance. Check the overkill branch of the flowchart honestly.
- **Paving a road to nowhere.** Building templates, codemods, and golden paths for a standard nobody has agreed to yet. Validate the destination cheaply (Rungs 4–5) before you pour the asphalt.

## Terms used

- **Spike** — a small, timeboxed, usually-throwaway implementation built to answer a specific feasibility question, not to ship.
- **Prototype** — a working partial implementation used to demonstrate an approach; broader than a spike, still not production code.
- **Benchmark** — a repeatable measurement of performance/cost under a defined workload; only as persuasive as it is representative and rerunnable.
- **Worked example** — real code showing what a proposed pattern looks like applied to an actual case from your codebase.
- **Migration guide** — a step-by-step transition document written from having actually performed the migration on something real.
- **Paved road / golden path** — tooling, templates, and defaults that make the recommended choice the easiest choice, so adoption happens without mandates.
- **Codemod** — an automated code transformation script that performs a migration mechanically across a codebase.
- **Crux** — the single specific claim a disagreement actually turns on; the thing an artifact must be scoped to.
- **Fait accompli** — presenting something as already done to foreclose a decision; the manipulative failure mode of prototyping.
- **Exchange model / currencies** — Cohen & Bradford's frame (*Influence Without Authority*): influence works by trading things people value; artifacts trade in the currencies of reduced risk and reduced effort.
- **Demo-ware** — a demo engineered to look more complete or robust than the underlying system is; a credibility time bomb.

## Going deeper

- **Cohen & Bradford, *Influence Without Authority*** — the exchange model behind this whole guide; read artifacts as pre-paid gifts in the currencies of risk-reduction and time.
- **Will Larson, *Staff Engineer*** — especially the material on "being right isn't enough" and getting things done without authority; artifacts are a core mechanism for closing the gap between correct and adopted.
- **Tanya Reilly, "Being Glue"** — the paved-road and enablement work in this lesson is adjacent to glue work; Rung 10 covers making it visible and valued.
- Look up **RFC/design-doc cultures that attach spikes as appendices** (common at doc-driven engineering orgs): the pattern of "claims in the doc, evidence in the linked artifact" is the mature form of Rung 4 + Rung 6 combined.
- Revisit **L05 (Socializing Before the Forum)** after this lesson: pre-wiring and artifacts compound — the pre-agreed evidence bar is nemawashi applied to experiments.
- Preview **L08 (Aligning Across Teams)**: migration guides and paved roads are the main tools for making *your* initiative cheap in *their* currency.

## Check yourself

1. Why does an artifact defuse a deadlock between two equally credible engineers when more discussion doesn't? Name at least two of the three mechanisms.
2. What is the single most important step to take *before* building a benchmark or spike, and what three things does it buy you?
3. You want to prove a migration is manageable. What makes a migration guide credible versus worthless, and what must you do before writing it?
4. Name three situations where building an artifact is the *wrong* move, and what to do instead in each.
5. Your benchmark shows your proposal is better on reads but worse on writes. How do you report it, and why is that the higher-influence play?

<details><summary>Answers</summary>

1. (a) It converts untestable predictions into checkable observations, so the room no longer has to adjudicate between two credible war stories; (b) it removes the credibility contest — the evidence doesn't care who produced it; (c) it gives the other side a face-saving retreat: they update on data rather than conceding to a person. Bonus mechanism: it shifts the geometry from adversarial (me vs you) to collaborative (both of us examining a third object).
2. Ask the skeptic "what would you need to see?" and get a pre-committed evidence bar. It buys you: confirmation the dispute is actually empirical (if no evidence would move them, don't build); precise scoping of the artifact; and co-ownership — a result measured against criteria the skeptic set is nearly impossible for them to dismiss.
3. Credible: written from actually performing the migration on a *real* (non-toy) service, including the failures, gotchas, and time it truly took. Worthless: written theoretically from the docs, because it will omit exactly the sharp edges that make migrations painful. You must migrate something real first — the guide is a trip report, not a brochure.
4. (a) Nobody actually disagrees — a conversation or one-pager is cheaper; talk first. (b) The dispute is about values/priorities/risk tolerance, not an empirical claim — name the tradeoff and get a decider (Rung 8). (c) The stakes are too small to justify days of work — concede or timebox a discussion. (Also acceptable: the decision is already made and the artifact would be hallway relitigation — go to disagree-and-commit, Rung 7.)
5. Report both results with equal prominence — lead with the mixed picture, don't bury the regression. Honestly reported downsides are a major credibility deposit: they prove your artifacts are experiments rather than ammunition, which makes every future artifact you bring more persuasive, and they let you address the weakness on your terms instead of having it discovered on someone else's.

</details>

## TL;DR

- Opinions deadlock because credibility is symmetric, predictions are unrefereeable, and positions attach to identity; artifacts dissolve all three.
- An artifact turns "you're wrong" into "let's look at this third thing together" — collaborative geometry instead of adversarial.
- Match the species to the crux: spike = feasibility, benchmark = faster/cheaper, worked example = what code looks like, migration guide = how bad the transition is, demo = does the story hang together, paved road = will people adopt it.
- Scope to the contested question *only*; hardcode everything uncontested; timebox; say "throwaway" out loud.
- Before building, get the skeptic's pre-committed evidence bar: "what would you need to see?" If nothing would move them, the dispute isn't empirical — don't build.
- Rerunnable beats reported: ship the harness, data, and commands so opponents can check you, not just watch you.
- Report results neutrally, downsides first-class — one buried regression costs more credibility than ten wins buy.
- Lower the cost of agreeing: migration guides, codemods, and paved roads make your option the lazy option, and nobody argues with a default.
- Skip the artifact when nobody disagrees, when the dispute is about values not facts, or when the stakes don't justify the hours.
- If the artifact proves you wrong, say so fast and publicly — it's the cheapest large credibility deposit you'll ever make.
