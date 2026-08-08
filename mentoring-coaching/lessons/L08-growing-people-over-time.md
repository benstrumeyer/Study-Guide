# Growing People Over Time — Goals, Delegation, Autonomy, Sponsorship

Everything up through Level 7 lives inside a conversation. You build trust in an interaction, teach a skill in a session, deliver feedback about one moment, coach one question at a time, have the hard conversation on one afternoon, diagnose one gap. Those are all real skills and you need every one of them. But none of them, alone, grows a person. A person is grown the way a career is grown: across quarters, through a sequence of assignments that get harder in a deliberate order, through ownership that gets handed over in stages, through rooms they were never in where someone said their name. This level is the long game — the difference between being good in the room with someone and being the reason they are a different engineer a year from now.

The shift in mindset is from *episode* to *arc*. A mentor who is excellent at Levels 2 through 7 but never operates at this level produces someone who is well-liked, well-taught in the moment, and gets useful feedback — and is in exactly the same job, with exactly the same scope, eighteen months later. That is not a failure of any single conversation. It is a failure to ever step back and ask: what is this person becoming, on purpose, and what am I doing about it structurally, not just conversationally?

## Growth goals: replacing "get better" with a picture you can check against

Most managers have a vague, warm sense that they want their people to grow. Vague warmth produces vague outcomes. A **growth goal** is specific enough that both of you could independently look at a piece of work in three months and agree whether it demonstrates the capability or not.

The test for a real growth goal: can you finish the sentence "I'll know they've got this when I see them ___" with something concrete? Compare:

- Vague (not a growth goal): "Sarah should grow as a technical leader."
- Specific (a real growth goal): "Sarah should be able to take a genuinely ambiguous problem — not a clear ticket, a fuzzy 'we have a reliability problem in checkout' — and come back with a scoped plan, a recommendation, and buy-in from the two other teams it touches, without me shaping the plan for her first."

Notice what the specific version does. It names the capability (turning ambiguity into a scoped plan, building cross-team buy-in), and it names the evidence you'd accept (a plan she produced, buy-in she got, without you pre-chewing it). That's a target you can actually aim assignments at, and a bar you can actually check work against later, instead of a feeling you'll have or not have.

A common failure mode here is setting growth goals that are actually *task* goals wearing a growth costume — "ship the payments migration" is a project, not a growth goal. The growth goal is the capability the project is meant to exercise: maybe it's "operate independently on a cross-team technical negotiation," and the payments migration happens to be the vehicle. Keep those two things distinct in your own head even when you only say the project name out loud to the person. If you conflate them, you'll declare success the moment the project ships, whether or not the capability actually got built — someone can ship a project entirely by being told what to do at every step, and you'll have learned nothing about whether they can now do it alone.

The other quiet failure is setting growth goals for the people who ask for them and letting everyone else drift. The quiet, steady performer who never brings you a career conversation is exactly the person a growth goal is *for* — they're easy to under-invest in precisely because they never make it uncomfortable for you not to.

## Delegation: the difference between a task and ownership

Delegation is the mechanism that actually builds capability, and it is where most well-intentioned mentors quietly under-deliver, because the version they practice is delegating *tasks*, which feels like delegation and isn't.

**Delegating a task** looks like: "Can you build the CSV export for the reports page? Here's the format, here's where it plugs in, ping me when it's done." The person executes and returns. They practiced execution. They did not practice deciding what to build, how to sequence it, who to loop in, what tradeoff to make when the spec turns out to be wrong, or how to communicate a delay. Those are the muscles that actually make someone senior, and a task, by definition, doesn't exercise them — you already did that thinking for them.

**Delegating ownership** looks like: "We have a reliability problem in checkout. I want you to own getting it fixed — figure out the actual root cause, decide what the fix looks like, loop in whoever you need to, and keep me posted on major decisions, but the plan and the calls are yours." Now they think, decide, communicate, and are accountable end to end. This is uncomfortable to hand over, for a specific and honest reason: they will do it differently than you would, and for a while, worse. If you cannot tolerate watching someone take a slightly worse path than the one you'd have taken — as long as it isn't actually dangerous — you will keep pulling ownership back to yourself, one "let me just clarify" at a time, until what you called delegation was a task with extra steps.

A concrete tell that you're only delegating tasks: you have already decided the approach before you hand the work over, and what you're delegating is the typing. A concrete tell that you're delegating ownership: you genuinely don't know what they're going to come back with, and you've made peace with that.

### The delegation ladder

You can't jump straight from "I do everything" to "you own everything" without stranding someone — that's not delegation, that's abandonment with a compliment attached. The **delegation ladder** gives you a graduated path:

1. **"I do, you watch."** You run the design review / write the incident postmortem / negotiate the scope cut, and they observe. This is modeling from Level 3, but aimed forward at a specific handover, not just general teaching.
2. **"You do, I watch."** They run it, live, with you present but silent unless something is actually going wrong. This is the hardest rung for the mentor, because your instinct will fire the instant they do something you wouldn't have — and the discipline is letting the small wrongness ride.
3. **"You do, I review."** They run it independently and bring you the result or the plan before it goes out the door. You're a checkpoint, not a presence.
4. **"You do."** No checkpoint. You hear about it after, same as anyone else on the team.

The mistake most mentors make is skipping rung 2 — going straight from watching them shadow you to full independence with a review gate, because rung 2 is genuinely uncomfortable to sit through. But rung 2 is where they build the reflexes under real stakes with a safety net still in the room. Skip it and the first time they're truly on their own is also the first time no one is there to catch the mistake that rung 2 would have caught cheaply.

You also have to move people down the ladder, not just up it, when the task changes. Someone who's earned "you do" on backend services is back at "I do, you watch" the first time they run an executive stakeholder negotiation — and treating them as a beginner there is not an insult, it's accuracy.

## Situational leadership: matching direction and support to the task, not the person

**Situational leadership** (Hersey and Blanchard) is the model that keeps the delegation ladder from becoming a single number you assign to a person forever ("Sarah is a rung-4 person"). The right amount of **direction** (how much you specify the how) and **support** (how much encouragement and presence you give) depends on two things, and both are *task-specific*: **competence** (can they actually do this thing) and **commitment** (do they have the confidence and motivation to do it right now).

Cross those two variables and you get four situations that call for genuinely different behavior from you:

- **Low competence, high commitment** — new but eager. Needs high direction, moderate support: tell them what to do and how, but their enthusiasm doesn't need much propping up yet. Over-supporting here ("you've got this!") without direction wastes their energy on the wrong things.
- **Low competence, low commitment** ("disillusioned learner" is the classic label) — they tried, it didn't go well, and now they're deflated. Needs high direction *and* high support: they need both the how and the encouragement, because direction alone without support reads as "you're failing" and deepens the deflation.
- **High competence, low commitment** — capable but unsure, often because they just got burned, or the stakes just jumped. Needs low direction, high support: they don't need to be told how, they need someone to believe in them out loud and let them find their footing. Giving this person a detailed how-to plan when what they need is "I trust you, go" is a common and costly mismatch — it reads as "I don't think you can do this" and confirms the very doubt you're trying to dissolve.
- **High competence, high commitment** — ready. Low direction, low support: get out of the way. Continuing to check in here reads as hovering and quietly signals distrust.

The critical insight, and the one people miss even after they've heard this model once, is that **competence and commitment reset per task**. Your most senior engineer, rock-solid at architecture reviews, is a low-competence, high-commitment beginner the first time they run incident command — eager, unsure of the mechanics, needing real direction. If you treat them by their overall seniority instead of their state on *this specific task*, you will under-direct someone who's actually drowning, or over-direct someone who's actually ready, and both mismatches erode the relationship: the first looks like abandonment, the second looks like distrust.

Practically, this means you have to actually ask, or actually watch, rather than pattern-matching from the person's job title. A useful habit: before handing someone a new kind of work, silently name where you think they sit on competence and commitment for *this* task specifically, and let that — not their seniority — set how much you say and how much you check in.

## Stretch assignments: the vehicle, not the reward

A **stretch assignment** is work placed deliberately a notch beyond someone's current demonstrated reach. It is the actual mechanism by which the growth goal gets exercised — a growth goal without a stretch assignment attached to it is a wish.

Two things make a stretch assignment work rather than backfire. First, it has to be genuinely *stretch*, not *cliff*. The zone of proximal development from Level 3 applies here at a longer timescale: work that's a small step beyond current reach builds; work that's wildly beyond it just produces a visible, demoralizing failure with no learning attached, because they don't yet have the scaffolding to even diagnose what went wrong. Calibrating this requires you to actually know what the person can currently do, not what you assume a person at their level "should" be able to do.

Second, it needs a **safety net** — not a net that catches the work before it goes wrong (that's rung 2 of the delegation ladder, "you do, I watch," dressed up), but a net that catches the *consequences* if it does go wrong. Concretely: "take the lead on this migration, and if it goes sideways, the blast radius is contained because we scheduled it for a low-traffic window and I'm on call to back you up" is a stretch with a net. "Take the lead on this migration during peak season with no one else briefed" is a stretch with no net — and the difference isn't the difficulty of the task, it's whether failure is survivable and recoverable. Growth requires the possibility of a stumble; it does not require the possibility of real damage.

A trap worth naming: stretch assignments feel like a reward you dole out to people who've earned it, so they quietly flow to the people who are already visible and already confident — the ones who ask for more scope. The quiet, competent person who never asks is the one most starved of stretch, and also often the one most ready for it.

## Letting them struggle inside the stretch

This is the discipline threaded through the whole level, and it's the one that costs you something real to practice, because rescuing someone feels like help and it is fast and it makes the discomfort in the room go away immediately. Letting someone struggle inside a stretch assignment they own means watching them take a path you wouldn't have taken, watching them hit the thing you already knew was going to be a problem, and not saying anything until they either solve it or ask.

The line to hold is between *unowned risk* and *survivable struggle*. If they're about to do something that breaks the safety net itself — ships to production during peak traffic without a rollback plan, tells a customer something that can't be walked back, burns a relationship they'll need later — that's not a stretch, that's an unmanaged risk, and you step in. If they're about to structure a project in a way you think is 20% less efficient than your way, or write a design doc that will need a second pass, or have a negotiation go a round longer than it needed to — that's the stretch working as intended, and stepping in costs them the actual learning.

A script for the moment you're tempted to rescue: instead of "actually, I'd do X," try "what's your plan if Y happens?" — which surfaces whether they've thought about the failure mode without handing them your answer. If they haven't thought about it, that's useful information about where they actually are, not a cue to take the wheel. If they have, and their plan is different from yours but sound, let it run.

## Autonomy as a deliberate, earned expansion

**Autonomy** — how much a person can decide and act without checking with you — is not a personality trait you either grant or withhold based on how much you like someone or how long they've been around. It is something you expand deliberately, as a direct function of demonstrated judgment on the specific kind of decision in question.

The operative word is *demonstrated*. Autonomy granted ahead of demonstrated judgment is negligence dressed up as trust — you're not empowering them, you're exposing them (and whatever they're working on) to a risk neither of you has actually earned the right to take. Autonomy withheld *after* judgment has been repeatedly demonstrated is the more common failure, and it's corrosive in a specific way: the person notices that doing the work well didn't change how much you check on them, and they correctly conclude that either you don't trust them or you don't notice — and either read demotivates.

The practical move is to make the criteria for expanding autonomy explicit rather than a mood you're in. "Once you've run three of these deploys with me watching and nothing's gone sideways, you run the next one solo" is a criterion. "I'll know when I'm comfortable" is not a criterion, it's a mystery the other person has to guess at, and people who are guessing at an invisible bar tend to either underperform out of caution or get quietly resentful when the bar moves without explanation.

## Career conversations

A **career conversation** is where growth goals, delegation, and autonomy get named out loud instead of just happening to someone via a sequence of assignments they never fully understood the logic of. Without this conversation, a person experiences their development as a string of tasks of unclear purpose; with it, they experience the same tasks as a plan they're a participant in.

A useful structure for this conversation, roughly once a quarter: "Here's the capability I think is the next real stretch for you — [name it specifically]. Here's an assignment I think builds it. Here's what I'll be watching for, and here's roughly the level of check-in I think makes sense right now, and here's what would tell both of us you're ready for me to back off further." This is not a performance review. It's forward-looking, collaborative, and it makes the invisible scaffolding visible — which, done right, is itself a form of respect: you're telling them the mechanism, not just administering it to them.

The mistake to avoid here is turning the career conversation into a monologue where you announce the plan. Ask what they think the next stretch should be before you offer yours — sometimes they'll name the same thing, which confirms you're calibrated; sometimes they'll name something you hadn't considered, which is information; and sometimes they'll reveal that what they actually want (say, deeper technical specialization) is different from what you were about to hand them (broader scope), and finding that out now saves you both a quarter of misaligned effort.

## Sponsorship: the move most mentors under-do

Everything discussed so far — growth goals, delegation, stretch, autonomy — is **mentorship**: things you say and do *to* the person, in the room with them. **Sponsorship** is a categorically different move: it's what you say *about* them when they are not in the room, and it's where you spend your own credibility, not just your time, on their behalf.

The distinction matters because mentoring and sponsoring feel similar from the mentor's side (both are "helping someone") but land completely differently for the person's career. Mentoring makes someone more capable. Sponsorship makes someone *known* — puts their name into rooms, projects, and decisions they had no way to get into on their own, because getting into those rooms requires social capital they haven't built yet, and you have.

Concrete acts of sponsorship look like: putting someone's name forward for the cross-team project everyone wants, when they weren't in the meeting where projects got assigned. Telling your skip-level, unprompted, "I want to flag — Priya's ready for more scope, and I think she'd be wasted staying where she is another cycle." Giving someone the visible, high-stakes presentation slot instead of taking it yourself because you'd do it slightly better. Saying, in the promotion calibration room, "I'll vouch for this" and meaning it costs you something if you're wrong.

The reason sponsorship is rare even among genuinely good mentors is that it costs something real and immediate, where mentoring mostly costs time. Sponsorship spends your credibility — if the person you vouched for stumbles on the stretch you got them, some of that lands on you. It also means giving up visibility you could have kept for yourself — every time you hand someone else the room instead of taking it, that's a room you weren't in. Good mentors do the first kind of generosity (time, attention, teaching) far more readily than the second (credibility, visibility), because the second one is genuinely scarier. That scarcity is exactly why it matters so much: mentors are common, and everyone remembers the person who spent real capital on them when they weren't there to say thank you.

A practical discipline: keep a running mental (or literal) list of people you could sponsor and rooms you're in that they aren't. Then treat "did I put someone's name forward this month" as a real question you ask yourself, not a nice-to-have that happens if it occurs to you. It rarely occurs to you on its own — that's the whole point of naming it as a discipline instead of an instinct.

## How this level fails quietly

The failure modes here are almost never dramatic. Nobody notices, in the moment, that a growth goal was never really written down, that a task got called delegation, that a stretch assignment never had a safety net, or that a sponsorship opportunity walked by unused. They notice eighteen months later, when they look up and realize the quiet steady performer plateaued, or the person who was ready for more scope two quarters ago is still doing the same work, or they, the mentor, are still the bottleneck on every decision because ownership never actually got handed over — just tasks with your fingerprints still on them.

The single best guard against all of it is the two-quarter horizon this level's Handle asks for: naming the capability, the assignment, the rung on the ladder, the direction/support mix, and the sponsorship act *in writing*, on a cadence, for more than the one or two people who make it easy by asking. Growth over time does not happen by being a good mentor in the room whenever someone shows up. It happens because someone — you — is holding the arc in mind when the person in front of you isn't.

## Prove it

The behavioral Handle for this level: for one person, write a two-quarter growth plan — the specific capability they are building, one stretch assignment that would build it, where they sit on the delegation ladder for it today and where you want them in three months, and how much direction versus support they currently need. Then name one concrete act of sponsorship — a room you will put their name into this quarter — and do it.

Completing this demonstrates that you can hold a person's development across a horizon longer than a single conversation: that you can turn "get better" into a growth goal specific enough to check against, tell the difference between delegating a task and delegating ownership, calibrate direction and support to the actual task rather than the person's general seniority, place a stretch assignment that grows rather than crushes, let someone struggle inside it instead of rescuing them the moment it gets uncomfortable, expand their autonomy on evidence rather than mood, and — the move most people skip — spend your own credibility on their behalf in a room they weren't in. Do all of that for one person, on purpose, and you have stopped being someone who helps well when asked, and started being someone whose people are visibly, structurally further along a year from now than they would have been without you.
