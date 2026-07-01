# Lesson 1 — Estimate, Target, Commitment: Three Words People Confuse

> **The number you say out loud in a meeting becomes a contract before you leave the room**: understanding the difference between a probabilistic forecast, a business wish, and a personal promise is the first thing that separates credible engineers from ones who are always "late."

**Tier:** Beginner  ·  **Lesson handle:** A restatement paragraph of one real feature plus three separate labeled lines: Estimate, Target, Commitment.

---

## Intuition

Picture a Saturday in late July. Your whole extended family is driving four hours to your house for a picnic. Three conversations are happening simultaneously, and they are not the same conversation.

**The weather app** says there is a 60% chance of sunshine between noon and four. That is an honest probabilistic forecast. The app is not making you a guarantee. It is telling you what its model thinks is most likely, given the data it has right now. It might be wrong. If it is wrong, you do not sue the app. You expected a probability, not a certainty.

**You** looked at that same forecast and decided you wanted sunshine, because you already bought twelve pounds of potato salad and rented a bouncy castle. "I want it to be sunny" is a target. It describes a desired outcome. The weather does not care. Targets are perfectly legitimate — they tell you which direction to aim — but a target is not a prediction and it is not a promise.

**Your in-laws** have already told the neighbors they are coming. You, trying to be a good host, said on the phone last week, "I promise it won't rain." Now you have made a commitment. If Saturday arrives gray and soggy, you will have some explaining to do. You signed up to be held accountable. The in-laws reorganized their weekend around your word.

Three people, three claims, all about the exact same Saturday. The weather app is estimating. You are targeting. Your in-laws are holding a commitment.

Now notice how easily these collapse into one. If the weather app said "sunny" and you told your in-laws "the app says sunny," they heard a commitment. If your mother-in-law said "so you're saying it'll be nice?" and you said "yeah, should be fine," you just made a commitment out of an estimate without meaning to. The words merged. The social contract was set. And on Saturday, when it rains, you are the one who lied — even though all you were doing was reading a forecast.

This is the meeting where "how long?" gets answered "three days" and that number becomes a deadline before you leave the room.

---

## What's Actually Happening

### Three distinct things with one shared name

In most engineering teams, the word "estimate" gets used to mean all three things at once, by different people, in the same sentence. The engineer says "estimate" and means a rough probabilistic forecast under uncertainty. The manager hears "estimate" and writes it in the project plan as a commitment. The business hears the project plan and treats it as a target they have already promised to a customer. By the time the feature is half-built, three different people believe three different things about what was agreed, and none of them are wrong — they just never disambiguated.

Here are the clean definitions.

**Estimate:** An honest probabilistic forecast of how long something will take, given what you know right now. It is your best inference from incomplete information. It carries implicit uncertainty. Being wrong is built into the concept — not because you are bad at your job, but because estimates are made before you have all the information. A good estimate names its own uncertainty. "About three days, but I haven't looked at the auth layer yet" is a better estimate than "three days" said with false precision.

**Target:** A date or duration that someone — a business, a manager, a customer — wants or needs the work to be done by. Targets come from the outside world: a sales cycle, a conference, a contractual penalty clause, a competitor launching, a founder's promise. Targets are real and legitimate inputs to planning. They are not estimates. A target does not become more achievable just because you declare it loudly. "We need this in two weeks" is a target. It says nothing at all about whether two weeks is feasible.

**Commitment:** A date you explicitly agree to be held accountable for. Commitments are promises. They should be made rarely and only when you genuinely believe you can deliver. A commitment based on a misunderstood requirement, or based on a target presented as a constraint, is a setup for failure. When you make a commitment, the other person reorganizes their world around your word. If you slip, you damage trust — not just around this project, but around every future estimate you give.

### How conflation happens in real life

The mechanism is almost always social pressure and ambiguity. The engineer is asked "how long?" in a group setting. There is no time to think. The manager needs a number for the plan. Saying "I don't know" feels weak. So the engineer says "maybe a week" — meaning a rough, uncertain, gut-level guess — and the manager types "one week" into the Gantt chart, which goes to the VP, who puts it in the customer email. The engineer's hedge ("maybe") got silently removed at each handoff. By the end of the day, a commitment exists that the engineer never made.

The reverse also happens. A manager sets a target — "we need this by the end of the quarter" — and the engineer accepts it without pushback, then privately thinks of that date as a commitment, and starts cutting corners to hit it, even though the actual customer expectation was more flexible. The target got heard as harder than it was.

**The key insight:** these three things are independent of each other. The target can be before, after, or perfectly aligned with the estimate. The commitment can match the estimate or it can be renegotiated. The engineer's job is to keep these labeled and separated, not to let the most anxious one in the room win by default.

### The direction of information flow

Targets flow inward from the business. They tell you what would make the organization happy. They are valuable information and you should know them before you estimate — not so the target influences your estimate, but so you can immediately flag when the gap between target and estimate is large, rather than discovering it two weeks before the deadline.

Estimates flow outward from your understanding of the work. They are your read of what's possible. They should be formed by looking at the work, not by looking at the target. An estimate formed by looking at the target is not an estimate; it is a rationalization.

Commitments flow both ways — they are a negotiated meeting point. You can push back on a target ("I can do this in three weeks, not two"). You can offer an accelerated option ("if we drop the export feature, I can hit the two-week target"). A commitment becomes real when both sides genuinely agree on what is being promised, with what scope, at what confidence level.

### The forecast-not-contract reframe

One of the most useful cognitive shifts in this entire subject: estimates are forecasts, not contracts. A weather forecast is not a promise. A financial projection is not a guarantee. An engineer's estimate is not a commitment.

This framing changes what "being wrong" means. If you made a forecast, being wrong is expected and manageable — the job is to be wrong by a knowable, shrinking amount as you learn more. If you made a contract, being wrong is a failure of character. Teams that treat estimates as contracts punish honest estimation and reward optimistic sandbagging. Teams that treat estimates as forecasts get better and better information over time, because nobody is penalized for updating their forecast.

The practical consequence: every time you give an estimate, you should be able to answer "what would change this number?" If you can't answer that question, you don't have an estimate yet. You have a number you invented to end the conversation.

### The "don't estimate what you don't understand" rule

The single most dangerous thing an engineer can do is estimate a requirement they haven't restated. Restating means: take the request, put it in your own words, describe what you think needs to be built, and say it back to the person who asked. Not because you're being pedantic. Because requirements are almost always underspecified, and the engineer's mental model of the work is almost always different from the requestor's.

"Add a search bar" could mean a simple filter over an in-memory list (two hours) or a full-text indexed search across millions of records with autocomplete and ranking (two months). If you estimate "a few days" without restating, you may have estimated the first thing while the business expects the second. Your estimate is not wrong — it is perfectly accurate for a scope that nobody agreed on.

An estimate of the wrong thing is worse than no estimate. At least no estimate surfaces the uncertainty. An estimate of the wrong thing gives everyone false confidence while the actual work silently grows.

The rule: before you say a number, restate the request in plain language. Confirm that your restatement matches what the person actually wants. Then, and only then, estimate.

---

## The Workflow (copy this)

Use this sequence every time someone asks you how long something will take.

**Step 1 — Receive the request without immediately answering.**
Resist the reflex to produce a number on the spot. Say "let me make sure I understand what you need" rather than guessing in real time under social pressure. If you are in a meeting, it is completely acceptable to say "I'll get back to you in an hour" rather than committing to a number you haven't thought about.

**Step 2 — Restate the request in your own words.**
Write a short paragraph (three to five sentences) describing what you think needs to be built, from the user's perspective. Include what the feature does, what it doesn't do, what the inputs and outputs are, and any constraints you're assuming. Do not include technical implementation — just the behavior.

**Step 3 — Check your restatement with the requester.**
Say: "Here's my understanding of what you're asking for — does this match?" Hand them the restatement or read it aloud. Listen carefully to corrections. If they correct you, you just saved yourself from estimating the wrong thing.

**Step 4 — Explicitly label what you're about to give.**
Before you say a number, say which of the three things you're giving: "This is my estimate, not a commitment." Or: "I understand the target is Friday — here's my current estimate against that target." Naming the type of thing you're saying removes ambiguity. It is not confrontational; it is precise.

**Step 5 — Give the estimate with its uncertainty visible.**
Don't say "three days." Say "probably three to five days, with three being if nothing surprising comes up in the auth layer, and five being if the session handling is more complex than I expect." The uncertainty is real. Hiding it does not make the project more predictable — it just delays when the slip becomes visible.

**Step 6 — If a commitment is expected, negotiate explicitly.**
If someone needs a commitment (not just an estimate), have a real conversation: "My estimate is three to five days. If you need a committed date, I need another hour to look at the auth layer first. I'm willing to commit to five days by end of next week, with the caveat that the export feature is out of scope." A commitment that gets negotiated explicitly is far more trustworthy than one that got assumed into existence.

**Step 7 — Write it down, labeled.**
After the conversation, send a brief written summary. "My estimate for [restated feature] is three to five days. No commitment has been made yet. The target is end of next week." This creates a shared record that prevents the estimate from being silently promoted to a commitment in someone else's notes.

---

## Produce the Artifact

The lesson handle is: **a restatement paragraph of one real feature plus three separate labeled lines.**

Take a real feature from your current work (or a plausible one if you're practicing). Fill in this template:

```
Feature request received:
"[Paste the original request here, verbatim or close to it]"

---

Restatement:
[Write 3–5 sentences in your own words describing what you understand needs to
be built. Cover: what the feature does, who uses it, what inputs it takes, what
outputs or effects it has, and any constraints you're assuming. Do not include
implementation details. This is behavior, from the user's point of view.]

---

Estimate:    [Your honest probabilistic forecast, with visible uncertainty.
             E.g., "3–5 days, assuming the API contract doesn't change."]

Target:      [The date or duration the business wants, if one was stated.
             E.g., "End of sprint (Friday)." If none was stated, write "None stated."]

Commitment:  [The date you are willing to be held to, if you've agreed to one.
             E.g., "None made yet — pending review of auth layer."
             Or: "Committed to 5 days, scope per restatement above."]
```

**Why this artifact matters:** the act of filling in three separate lines forces you to notice when they are the same — which is often the moment you realize you silently accepted a target as a commitment, or that you're being asked to commit without a real estimate. The gap between "Estimate" and "Target" is information. A ten-day estimate against a two-day target is not a failure; it is a fact that needs to surface now rather than on the due date.

Do this artifact for one feature a day for a week. You will be surprised how often "Target" was where your number came from.

---

## Pitfalls

**Pitfall 1: The silent commitment — saying an estimate out loud in a room**

The tell: you say "probably two weeks" and nobody says anything, but when you check the project plan later, the deadline is two weeks from today.

Fix: explicitly label what you're giving before you say the number. "This is an estimate, not a commitment." If you can't say that out loud in the room because it feels awkward, that feeling is social pressure overriding your professional responsibility. Practice saying it until it feels normal. The awkwardness dissolves after the third or fourth time, and people start to respect the precision.

**Pitfall 2: Estimating the request you heard, not the request they meant**

The tell: you estimated quickly, the work starts, and mid-way through someone says "oh, I thought this was also going to include X." X is not in your restatement. X would have doubled the estimate.

Fix: restate before you estimate, every single time, no exceptions. The restatement takes two minutes. Discovering scope mismatch mid-sprint costs two weeks. The ROI is absurd. Make the restatement a habit so rigid that skipping it feels strange.

**Pitfall 3: Treating the target as the estimate**

The tell: someone says "we need this in two weeks" and you say "okay, two weeks" without ever independently forming an estimate. You have now given a commitment dressed as an agreement, with no internal forecast behind it.

Fix: always form your estimate first, privately, before learning the target. If you already know the target, note it but consciously set it aside while you estimate. After your estimate is formed, compare it to the target. If they match, great. If they don't, now you have real information to surface: "My estimate is three weeks; the target is two weeks. Let's talk about what we do with that gap."

**Pitfall 4: The single number with no visible uncertainty**

The tell: you say "three days" with confident finality, when what you actually believe is "somewhere between two days and two weeks, depending on things I haven't looked at yet."

Fix: never give a point estimate unless the uncertainty is genuinely small. Give a range. Give a best case and a most likely case. Name what would push you toward the worse end. "Three days if the API is stable; up to a week if we have to build a retry layer" is not a weakness. It is accurate. The person receiving the estimate now knows what to watch for. The single confident number creates false precision and, when the work takes longer, sounds like you were wrong when you were actually just hiding the distribution.

**Pitfall 5: Agreeing to a date to avoid looking slow or difficult**

The tell: you feel the social pressure in the room, the target is clearly what the manager wants to hear, you don't want to be the blocker, so you say "sure, I can do that" — even though your gut says it's too tight.

Fix: recognize this impulse for what it is. You are not protecting yourself or the project by agreeing. You are deferring a problem and making it larger. A two-minute uncomfortable conversation now — "I'd need to look at the scope more carefully before I can commit to that date" — prevents a three-day uncomfortable conversation when the feature slips. Protect your credibility by being honest early. The manager who learns they can trust your estimates is easier to work with than the one who has learned you always say yes and usually slip.

**Pitfall 6: Using the commitment as the estimate because "they're the same number"**

The tell: you committed to five days, so you stop thinking about whether it will actually take five days. Five days is just the number now.

Fix: keep the commitment and the estimate conceptually separate even when they happen to be the same number. The commitment is social/professional. The estimate is epistemic. You can commit to five days and privately believe it'll be four, or privately believe there's a 30% chance it runs to seven. The commitment tells others when to expect delivery. The estimate tells you how to plan your own work and when to raise an alarm. If your private estimate starts drifting above your commitment, that is the signal to have a conversation — not to work nights to paper over the gap.

---

## Terms Used

- **Estimate:** An honest probabilistic forecast of how long a piece of work will take, made under conditions of incomplete information. Estimates carry inherent uncertainty; being wrong is expected and not a failure of character.

- **Target:** A date or duration that the business, a manager, or a customer wants the work completed by. Targets are real and valuable planning inputs but they are not predictions — they describe desired outcomes, not likely outcomes.

- **Commitment:** A date you explicitly agree to be held accountable for. Commitments are promises. They should be made deliberately, after forming an honest estimate, and only when you genuinely believe delivery is achievable.

- **Forecast:** A term largely synonymous with estimate in this context; emphasizes the probabilistic, updateable nature of the number. Forecasts are not contracts. A forecast can be revised as new information arrives without that revision being a failure.

- **Probabilistic estimate:** An estimate that expresses a distribution of possible outcomes rather than a single fixed number — for example, "three to five days, most likely four." Probabilistic estimates are more honest than point estimates because the uncertainty in the work is real.

- **Point estimate:** A single number stated as the answer — "three days" — with no visible range or uncertainty. Point estimates hide real uncertainty and are frequently misinterpreted as commitments.

- **Restatement:** The practice of taking a feature request and describing it back in your own words, covering what the feature does, who it serves, and what constraints apply — before forming any estimate. Restating reveals scope mismatch before work begins.

- **Planning fallacy:** The well-documented human tendency to underestimate how long tasks will take and overestimate how efficiently we will work — even when we have experience of being wrong before. Naming it does not cure it; specific practices (decomposition, reference classes, ranges) are the countermeasures.

- **Optimism bias:** The tendency to assume things will go better than the evidence base suggests. A cousin of the planning fallacy. Shows up as consistently underestimating, ignoring worst-case scenarios, and assuming past slip rates don't apply to this project.

- **Cone of uncertainty:** The observation that estimate accuracy improves as work progresses. Early in a project, the range of possible outcomes is wide; as you learn more, the cone narrows. This is normal and expected — not a sign of poor planning.

- **Scope:** The set of features, behaviors, and constraints that define what is being built. Scope is almost always underspecified at estimation time. Restating the request is the tool for surfacing scope ambiguity before it becomes a mid-project surprise.

---

## Going Deeper

**Read:** Almost any serious writing on software estimation spends its first chapter on this distinction. Steve McConnell's writing on software project management treats the conflation of estimates and commitments as a primary cause of project failure. Tom DeMarco and Timothy Lister's work on software risk points to the same social dynamics — the pressure that turns estimates into commitments in real-time.

**Practice:** For the next five working days, fill in the artifact template for every piece of work you estimate — even small ones. After a week, look at the "Target" lines. How often was the target clearly where your estimate came from? How often did you fill in "None made yet" under Commitment, and did that feel honest or like you were actually already committed?

**Practice:** Next time someone asks you "how long?" in a meeting, say out loud "let me make sure I understand what you need first" before saying a number. Notice the reaction. Usually the room relaxes rather than tensing up — people are more comfortable with someone who takes the question seriously.

**Practice:** Find a recent project where you shipped late. Working backward: was there a moment where an estimate became a commitment without explicit agreement? Who set the target? When was the commitment actually made, and by whom? This forensic exercise is more valuable than any abstract framework.

**Bridge to Rung 2 — Decomposition:** Now that you can name what you're giving (estimate vs. target vs. commitment), the next question is: how do you form a better estimate in the first place? The answer is not to stare at the feature and guess harder. The answer is to break the feature into pieces small enough that each piece is imaginable — where you can mentally picture the steps, not just the label. That is the subject of Rung 2. An estimate of a whole feature is almost always worse than the sum of estimates of its parts, because decomposition forces you to encounter the parts you'd forgotten. The "add a search bar" estimate becomes much more accurate the moment you list out: design the UI component, wire up the query handler, handle empty results, handle errors, write tests, deploy and configure the index — and realize that "configure the index" is a task you've never done before. That realization is exactly what Rung 2 is built around.
