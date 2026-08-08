# Raise Risks and Escalate Early

> **The communication that builds trust**: surface bad news, slipping timelines, and emerging risks early and in writing while there's still room to act — and escalate as a framed decision, not a complaint.

**Tier:** Advanced  ·  **Lesson handle:** A risk-raising memo for a real risk you're sitting on — stating the risk, likelihood, impact, what you've tried, and the specific decision or help you need — plus a scripted version of the hardest disagree-up conversation you're avoiding.

---

## Intuition

Imagine a small kitchen fire. A dish towel catches a flame near the stove. At that exact moment, you have three good options: smother it with the towel, hit it with a glass of water, slide a lid over it. It takes about eight seconds. The fire is over. You tell your roommate what happened. Life continues.

Now imagine you notice the towel is smoking and think: *it's probably fine, let me just watch it for a minute.* A minute passes. You think: *it's only a little bigger, maybe it will burn itself out.* Another minute. Now the cabinet above it has caught. Now the wall. Now you're outside in socks waiting for the fire department and trying to remember if your laptop was in the kitchen.

The towel-smothering phase is a solvable problem. The fully-involved kitchen is a crisis — and crises have two features that problems don't: they are expensive, and they require someone to be blamed.

Risks in engineering projects follow exactly this trajectory. A dependency you're not sure will be ready on time is a towel catching a spark. In week two of a twelve-week project, you have twelve options for what to do about it: descope, negotiate the date, parallelize, find an alternative, escalate to accelerate. By week eleven, most of those options are gone. What remains is: scramble, slip the date, or ship something broken — and then explain it at the retrospective.

The lesson is not about catastrophizing or raising false alarms. It's about building the instinct to surface the smoke while water is still a viable response. That instinct — and the willingness to put the risk in writing before you're certain it's a real problem — is one of the sharpest distinguishing marks between engineers who are trusted with large scope and engineers who aren't.

---

## What's Actually Happening

### The wait-one-more-day instinct

Nearly every engineer has felt it. You notice something that might be a problem. You run a quick calculation: there's still time, it might resolve itself, raising it now will look like you're panicking, you don't want to distract your manager with things that might not be real, you'll give it a few more days to see how it develops.

This instinct is understandable. It comes from a genuine place — a desire not to waste people's time, not to look like you can't handle things, not to be the person who cried wolf. The problem is that the instinct is calibrated backwards. Raising a risk early almost never costs anything. Raising it late almost always does.

There's also a timing asymmetry that makes the wait-and-see approach feel safer than it is. When you decide to wait, you are making a bet: "This will either resolve itself or I'll have enough time to address it later." But you're making that bet at the moment of maximum uncertainty. You know the least about how bad it will get at exactly the moment you're deciding whether to raise it. By the time you're certain it's a real problem, the decision space has already narrowed.

The heuristic that reliably works better: raise a risk as soon as you estimate there's a meaningful chance it will affect scope, timeline, or quality and you don't have a clear path to addressing it unilaterally. "Meaningful chance" doesn't mean certain — it means real enough that someone with more context or authority might want to know. You are not the only decision-maker on the project. Keeping a risk to yourself because you're not sure it's serious is, unintentionally, making a decision on behalf of people who didn't ask you to.

### Decoupling raising from admitting

The single biggest psychological barrier to early risk-raising is the fear that it sounds like an admission of failure or incompetence. "If I tell my manager the integration might slip, they'll think I don't know what I'm doing." "If I flag this dependency gap, they'll wonder why I didn't catch it sooner."

This fear inverts the actual signal. Most experienced engineering leaders interpret early risk-raising as exactly the opposite of incompetence — it signals that you have a clear enough picture of your work to see problems coming, and that you care more about the outcome than about appearing infallible. The engineers who never raise risks until they blow up are not seen as competent and in-control; they're seen as black boxes with unpredictable explosions.

Think about who you want watching your back on a complex project. You want someone who will tell you when something looks wrong while there's still time to do something. That's the teammate who says "I think this assumption might be off — I wanted to flag it before we bake it in." That's not weakness. That's the highest-value behavior on a cross-functional team.

There's a useful reframe: raising a risk is not saying "I have failed." It is saying "I am doing my job, which includes giving you the information you need to help me succeed." The risk belongs to the project. You are simply the person who spotted it first.

### What "raising it well" actually means

Flagging a risk badly is worse than not flagging it. If you walk up to your manager and say "I'm really worried about the auth service dependency, I don't think this is going to work," you've transferred anxiety without transferring information. Your manager now has a vague bad feeling and no way to act.

A well-formed risk has five parts:

**1. The risk itself — stated as a factual possibility, not a feeling.** "The auth service team's current roadmap has them finishing the OAuth2 endpoint in week 10. We need it in week 8. If it slips, our login flow cannot ship."

**2. Likelihood — your honest estimate.** You don't need a precise number. "Based on the auth team's last three delivery windows, I'd estimate a 50–60% chance this comes in late" is more useful than "it's risky." Give your reader a calibrated signal they can act on. If you genuinely don't know, say so and say what you'd need to find out.

**3. Impact — what actually happens if the risk materializes.** "If we don't have the OAuth2 endpoint, the login screen shows an error and no new users can activate their accounts. That blocks the Q3 launch." Impact stated in concrete, audience-relevant terms. Not "it's bad" — "this specific thing cannot happen."

**4. What you've already tried.** This is the part most engineers skip, and it's the part that most clearly signals maturity. "I've spoken to Jenna on the auth team. She confirmed the timeline. I've looked for alternative auth libraries we could use in the interim — there are two candidates but both would require a security review that itself takes two weeks." Now your reader knows you've worked the problem, not just spotted it.

**5. The specific decision or help you need.** This is the most important part. Don't raise a risk and leave the reader to figure out what to do about it. "I need one of two things: either confirmation that the auth timeline can be pulled in to week 7 (which probably requires your intervention), or a decision that we descope login-via-OAuth2 for launch and ship with password auth only." A specific ask converts a worry into an action item.

A risk raised with all five parts reads as driving an outcome. A risk raised without them reads as dumping anxiety.

### Escalation defined

Escalation is a loaded word. People hear it and think: going over someone's head, making someone look bad, crisis mode, last resort. None of those connotations are quite right.

Escalation, properly understood, is simply taking a blocker or decision to the right altitude to get it resolved. It's what you do when a problem cannot be solved at the level where it currently sits — either because the decision requires authority you don't have, or because the tradeoffs span more than one team, or because time pressure means waiting for normal channels to resolve it isn't viable.

The key word is "framed." Escalation that lands well presents a decision with options and a recommendation. It does not present a complaint. The difference is enormous:

*Complaint:* "The auth team keeps missing their commitments and now we're going to miss our launch date. Something needs to happen."

*Framed escalation:* "We have a decision to make about the Q3 launch. The auth team's OAuth2 endpoint will likely land in week 10, two weeks after we need it. I see three options: (A) pull in auth team resources to accelerate — this requires your coordination with their director; (B) descope OAuth2 for launch and ship with password auth, adding OAuth2 in the first post-launch release; (C) slip the launch date by two weeks. I'd recommend option B because it maintains the launch date, and password auth is functional for our user base. I'd like your decision on this by Thursday so we can replanning accordingly."

The first version puts your manager in a bad mood. The second version makes their job easier. You have given them the context they need, the options that exist, your recommendation and the reasoning behind it, and a specific deadline for the decision. They can now act.

### Choosing the altitude

One of the judgment calls escalation requires is picking the right level. You want the lowest level that can actually decide. Escalating too high bypasses people who should be involved and creates political friction. Escalating too low wastes time because the person you're raising it to can't actually resolve it.

The signal for "too low" is: the person you're escalating to would need to escalate it themselves to move it. The signal for "too high" is: there are one or two levels between you and the person you're raising it to who would feel blindsided and whose cooperation you'll need going forward.

When a risk spans two teams, escalate to the manager who is above both teams — not to your manager alone. When a risk is within your team but beyond your authority to resolve, escalate to your manager. When a risk requires an executive decision about scope or strategy, it goes to whoever holds that authority. If you're uncertain, err toward going up one level rather than two — it's easier to be redirected than to repair a relationship you went around.

Over-escalation has real costs. It signals that you don't have judgment about what needs senior attention. It trains leadership to see you as someone who brings everything to them. It can damage your relationship with the person you bypassed. Under-escalation also has real costs — the problem doesn't get resolved, and you end up raising it late when it's a crisis anyway.

```mermaid
flowchart TD
    A["Blocker or risk identified"] --> B{"Can I resolve this<br/>myself?"}
    B -->|Yes| C["Resolve it — no escalation needed"]
    B -->|No| D{"Is it contained<br/>within my team?"}
    D -->|Yes| E["Escalate to my manager"]
    D -->|"No, spans teams"| F["Escalate to the manager<br/>above both teams"]
    E --> G{"Would they need to<br/>escalate it further?"}
    F --> G
    G -->|Yes| H["Go one level higher"]
    G -->|No| I["Right altitude reached"]
```
*Picking the lowest level that can actually decide — too low wastes time, too high burns trust.*

### Disagreeing up

Escalation is sometimes about more than a logistical blocker — sometimes you genuinely disagree with a decision that's been made, and the person who made it outranks you. This is one of the most uncomfortable situations in engineering work, and one of the most important to handle well.

The instinct is usually one of two extremes: either capitulate immediately ("okay, you're probably right") even when you think they're wrong, or dig in past the point of usefulness ("I just don't think this is the right call"). Neither serves you or the project.

Holding the line productively requires separating two things: the technical or strategic reality you believe you're seeing, and the relationship with the person you're disagreeing with. These are not at odds unless you let them become so.

What works: be specific about what you see and why it concerns you, frame it in terms the other person cares about, invite them to update your model, and be genuinely open to being wrong.

"I want to make sure I understand the decision before we proceed. My concern is that shipping the feature without rate limiting exposes us to the kind of abuse we saw on the old API — I've seen it take down a service in a weekend. If you see a mitigation I'm missing, I'd want to understand it. If the tradeoff is accepted and we're watching it closely, I can work with that — I just want to confirm we've thought it through."

This is not a challenge. It's a professional adult making sure a real concern is visible to someone with authority over the decision. Notice what it's doing: it names the specific risk, grounds it in a concrete example, explicitly asks for the information that might update your view, and signals willingness to proceed if the decision is made with awareness of the tradeoff.

The thing to tailor is the frame. A VP of Engineering thinks about reliability, team morale, and roadmap. A product director thinks about user impact, competitive position, and quarterly goals. A CTO thinks about organizational direction and long-term technical debt. Presenting the same concern in the frame that is relevant to your audience is not manipulation — it is translation. You are doing the work of making sure your real concern is intelligible to the person who can act on it.

What to genuinely give up: the idea that winning the argument is the point. Sometimes you raise a concern, the other person hears it, and they still make the call you disagreed with. That is a legitimate outcome. Leadership has context you don't have. Priorities you can't see. Constraints you're not aware of. "I heard your concern, we've weighed it, and we're proceeding" is a complete sentence. What you do next matters.

### Disagree and commit

Disagree-and-commit is one of those phrases that gets repeated so often it starts to sound hollow. It isn't.

The concept is: you voiced your concern through the right channel. You were heard. The decision went against you. You now execute the decision with full effort and genuine alignment, as if it were the decision you would have made yourself.

This is harder than it sounds. The temptation after losing an argument you care about is to hold something back. Not to work badly, exactly, but to hedge. To not quite pull in the same direction. To mentally prepare the "I told you so" for when things go wrong. To be slow to contribute extra effort to something you didn't believe in.

That is not disagree-and-commit. That is disagree-and-quietly-undermine, which is one of the most damaging behaviors a senior engineer can exhibit, because it's hard to see and it poisons outcomes in ways that are easy to attribute to the decision rather than to the half-hearted execution.

Genuine commit means: once the decision is made, you stop arguing (in private and in public), you execute as if you believed in it, and you proactively solve the problems the decision creates — including problems you predicted. If you predicted a performance issue, you don't wait for it to surface; you instrument it, watch for it, and solve it early. Because now it's your problem too.

What do you get in return? The reputation for being someone who can be trusted in a disagreement. That is enormously valuable. If people know you'll raise real concerns and then execute genuinely, they'll bring you into hard decisions early. They'll take your pushback seriously because they know it's substantive and not political. The ability to disagree up productively, and then commit without reservation, is one of the clearest signals of senior professional maturity.

### The "I was right" trap

There is a particularly corrosive behavior that sometimes follows a decision you opposed when it goes wrong: using it as social currency. Saying "I told you so" — explicitly or with the raised eyebrow, the carefully casual "yeah, I thought this might happen" — in a way that frames the failure as a vindication.

It feels satisfying in the moment. It does real damage over time.

Being right at the expense of the team doesn't make you valuable — it makes you the person who was more interested in their own track record than in the outcome. It signals that you raise concerns not to solve problems but to create a paper trail that protects you if things go wrong. It makes people less likely to bring you into discussions early, because early involvement is where you'll find the most to criticize and therefore the most material for future vindication.

The senior engineer's version of "I told you so" is: the problem emerged, you already had an intervention ready because you prepared for it, you executed and it got fixed. The outcome was better than it would have been. No one needs to know you saw it coming. They will notice.

Vindication is a consolation prize. It confirms you were right. It costs you the thing being right was supposed to get you: influence over what happens next.

---

## The Workflow (copy this)

**Step 1 — Detect.** Notice the signal. A dependency you're not sure about. A timeline that looks optimistic. An assumption that hasn't been validated. An external factor that could shift. The earlier you catch it, the more options you have.

**Step 2 — Qualify quickly.** Is this genuinely outside your ability to resolve alone? Does it affect timeline, scope, or quality in a way that matters to the project? Does it involve a decision someone else owns? If yes to any of these, it's worth raising.

**Step 3 — Do the five-part framing before you write anything.** Risk / Likelihood / Impact / What you've tried / The specific ask. If you can't articulate all five, figure out the missing piece before you escalate. The missing piece is usually either "what have I actually tried?" or "what exactly do I need?"

**Step 4 — Choose the altitude.** Who is the lowest person who can actually resolve this? If it requires authority your manager doesn't have, your manager still hears it first and escalates with you or on your behalf. If it spans teams, you need the common manager above both teams.

**Step 5 — Raise it in writing.** Write the memo or message. Even if you'll also have a verbal conversation, put it in writing somewhere durable so there's a record of when it was raised and what the state was. This protects everyone, including you.

**Step 6 — Be explicit about your timeline.** "I need a decision on this by Friday because the replanning will take the weekend and we start implementation Monday." A risk raised without a decision deadline often doesn't get resolved — it gets acknowledged and forgotten.

**Step 7 — Drive to a decision.** Don't raise it and wait. Follow up. Ask "do you have what you need to make a call on this?" Check in at the deadline you named. The risk is yours to resolve — you've just enlisted help.

**Step 8 — Commit to the outcome.** Once a decision is made, execute it. If you disagreed, that disagreement is now closed. If the outcome creates new risks, track them — but track them as new risks, not as evidence that the first decision was wrong.

---

## Produce the Artifact

Two templates: the risk-raising memo, and a script for the disagree-up conversation.

### Template A — Risk-Raising Memo

```
Subject: [RISK] <one-line summary> — Decision needed by <date>

**Risk:** <What might happen. One to two sentences, factual, specific.>

**Likelihood:** <Your honest estimate and the basis for it.>
  e.g. "I estimate ~60% based on the auth team's last three delivery windows
  and the current backlog I can see in their tracker."

**Impact if it materializes:** <What specifically cannot happen or gets delayed.
  State it in terms the reader cares about.>
  e.g. "New user login fails. Q3 launch cannot proceed as planned."

**What I've already tried:**
- <Action 1 and outcome>
- <Action 2 and outcome>
- <What I wasn't able to resolve unilaterally and why>

**The decision I need:**
  Option A: <Description> — <tradeoff>
  Option B: <Description> — <tradeoff>
  Option C: <Description> — <tradeoff>

  My recommendation is Option [X] because <brief reasoning>.

**I need this decision by <date/time> because <specific constraint>.

Happy to discuss — I wanted to make sure this was visible and in writing.
```

### Template B — Disagree-Up Script

Use this to structure a conversation where you need to hold the line on something with someone who outranks you. Adapt freely — the goal is to keep all four parts.

```
1. STATE YOUR UNDERSTANDING FIRST (shows you've heard them, defuses defensiveness)
   "I want to make sure I understand the decision: we're going to [restate it
   accurately, including the reasoning you've heard]."

2. NAME YOUR SPECIFIC CONCERN (factual, not emotional; grounded in impact)
   "My concern is [specific thing] because [concrete consequence].
   I've seen [concrete data point or analogous situation] that makes me
   think this is a real risk, not just theoretical."

3. ASK FOR THE INFORMATION THAT WOULD UPDATE YOU (genuine, not rhetorical)
   "If there's a mitigation I'm not seeing, or context that changes
   the calculus, I'd really want to understand it — it's possible
   I'm missing something."

4. SIGNAL GENUINE WILLINGNESS TO COMMIT
   "If the decision stands with awareness of this tradeoff, I can
   work with that — I just want to make sure we've weighed it and
   someone owns watching for [the specific risk]."
```

---

## Pitfalls

**Pitfall 1: The hopeful silence.**
The tell: you're aware of a real risk but haven't raised it because you're hoping it will resolve itself. The calendar keeps advancing. Fix: make a rule for yourself — if you've thought "I hope this works out" about something project-relevant more than twice, it is time to write the memo. Hope is not a plan, and silence is an active choice to keep information from people who might be able to help.

**Pitfall 2: The late surprise.**
The tell: you raise a risk in week 10 of a 12-week project, framing it as "something that just came up" — but looking back, the signals were visible in week 4. Fix: track your concerns explicitly. A personal log of "things I'm watching" with dates is enough. It makes latent risks visible to you and trains the habit of raising them before they become certain.

**Pitfall 3: The unframed problem-dump.**
The tell: you raise the risk but don't do the five-part framing. You deliver the anxiety without the structure. "I'm worried about the auth timeline and I think we might be in trouble" lands on your manager as a new problem with no handle. Fix: do not send the message until you have all five parts. If you don't have likelihood, estimate it. If you don't have the ask, sit with it for twenty minutes until you do. Framing is your job, not theirs.

**Pitfall 4: Escalating to the wrong altitude.**
The tell: you escalate to your manager, they acknowledge it, but nothing changes — because they don't have the authority to decide it either, and they're hoping it resolves itself too. Or you escalate to a VP who is frustrated that it didn't go through the director first. Fix: spend one minute asking "who can actually make this decision?" before you write. If it's your manager, great. If it's above your manager, tell your manager first and be explicit that it may need to go higher.

**Pitfall 5: The relationship-burning disagreement.**
The tell: you disagree with a decision and the conversation tips from "making sure a concern is visible" to "I'm right, you're wrong, and I intend to win this." The other person gets defensive; you get louder; the relationship cools. Fix: watch for the moment when you stop being curious and start being righteous. That is the moment to explicitly slow down. "I realize I'm pushing hard on this — let me step back. What's the piece of context I might be missing here?"

**Pitfall 6: The fake commit (quiet sabotage).**
The tell: you said "sounds good, let's go with that" but you are not executing with full effort. You're moving slowly on the things you disagreed with. You're not proactively solving the downstream problems. You have a mental ledger of how this decision is going to go wrong. Fix: if you genuinely cannot commit, say so explicitly and work through it before the meeting ends. "I want to be honest — I'm not fully aligned on this yet. Can I understand the reasoning better?" Fake alignment is worse than honest disagreement.

**Pitfall 7: The reserved told-you-so.**
The tell: something went wrong in the way you predicted, and you bring it up in a way that establishes you were right rather than in a way that solves the problem. Fix: when things go the way you feared, your first sentence is about the solution, not the prediction. "We're seeing the performance issue I was worried about — I've got a candidate fix and I can deploy it tonight if that's helpful." That is what being right is supposed to look like.

---

## Terms Used

- **Ask (the request):** The specific action, decision, or information you need from the reader. In a risk memo, the ask is always a decision — not just acknowledgment, but a choice among options.

- **Blast radius:** The scope of impact if a risk materializes — how many teams, users, or capabilities are affected. Useful for calibrating urgency when framing a risk.

- **Blocker:** Something that prevents progress on a task or project that cannot be resolved at the current level of authority.

- **Burden of understanding:** The cognitive work required to interpret a message. In risk-raising, the writer's job is to do this work so the reader can act without having to reconstruct the situation from scratch.

- **Defended tradeoff:** A choice between options where the reasons behind the choice are made explicit. An escalation is not useful unless it shows you've weighed the options — not just that you know options exist.

- **Disagree and commit:** The practice of voicing genuine disagreement through the right channel, then executing the decided direction fully and without reservation once the decision is made.

- **Disagree up:** To hold a substantive position that differs from someone who outranks you, doing so constructively, specifically, and with genuine openness to being updated.

- **Escalation:** Taking a blocker, risk, or decision to the altitude in the organization that has the authority to resolve it. Done well, it reads as driving an outcome; done badly, it reads as complaining or tattling.

- **Framing:** The work of structuring a situation — what the problem is, what the options are, what you recommend — so that the reader can act. Framing converts a worry into a decision.

- **Likelihood:** An honest estimate of how probable a risk is. Does not need to be precise, but should be calibrated — distinguishing between "possible" and "likely" matters for how urgently a reader prioritizes it.

- **Psychological safety:** The shared belief on a team that it is safe to speak up, raise bad news, and admit uncertainty without punishment. Raising risks early is a behavior that builds psychological safety over time.

- **Risk:** A potential future event that, if it materializes, would negatively affect scope, timeline, quality, or another project objective. Risks are not certainties — they are possibilities worth managing.

- **Round-trip:** An unnecessary back-and-forth between sender and reader caused by the sender's message being incomplete or ambiguous. A well-formed risk memo eliminates the round-trip by giving the reader everything they need to act.

- **Shared context:** The common background understanding that enables a team to interpret information the same way. Escalation often fails because the person receiving it lacks the context to act — providing context is part of the escalation.

- **Stakeholder:** Anyone whose interests, authority, or work is relevant to a decision. Choosing the right escalation altitude means identifying which stakeholder can actually resolve the issue.

- **Status update:** A regular communication about progress, blockers, and outlook. Distinct from a risk memo — a status update is routine, a risk memo is triggered. Both are necessary.

- **Writing as thinking:** The practice of using the act of writing to clarify your own understanding. The discipline of completing all five parts of a risk memo often reveals that you don't yet know the ask — which is itself valuable information.

---

## Going Deeper

**Read:**
- Any writing on "disagree-and-commit" from engineering leadership retrospectives is worth finding — look for firsthand accounts of what it actually feels like to execute after losing an argument, not just the principle stated abstractly.
- Andy Grove's *High Output Management* has durable thinking on the mechanics of escalation — what it means for information to travel at the right altitude in an organization.
- Jeff Bezos's writing on the difference between one-way and two-way door decisions is relevant to calibrating how hard to fight before committing.

**Practice:**
- Look at your current project. Find one thing you've thought "I hope this works out" about in the last two weeks. Write the five-part risk frame for it — risk, likelihood, impact, what you've tried, the specific ask. Then decide whether to send it.
- Find a disagreement you've been hedging on — something you didn't push back on as directly as you could have. Draft the disagree-up script for it. Even if the conversation has already passed, writing the script builds the muscle.
- After the next decision you disagree with and execute anyway, spend five minutes reflecting: did you commit fully? Did you mentally reserve the told-you-so? What would genuinely executing have looked like?

**Bridge to Rung 8 — Cross-Team Coordination:**
Everything in this lesson assumed you're raising risks within a team or up a single reporting chain. Rung 8 takes the same skills into harder terrain: the teams you need to coordinate with don't report to anyone above you, the decisions span organizational boundaries, and you have influence but not authority. The risk-raising memo becomes the cross-team dependency flag. The disagree-up script becomes the alignment conversation across teams that have different priorities and no shared manager. The instincts are the same; the surface area is much larger and the path to resolution runs through relationships instead of reporting lines.
