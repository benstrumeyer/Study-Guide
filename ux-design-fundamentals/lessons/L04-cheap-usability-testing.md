# L04 — Run a Cheap Usability Test and Watch People Struggle

> **The most important skill in UX isn't designing the interface — it's watching someone fail to use it and keeping your mouth shut.**

**Tier:** Novice  ·  **Lesson handle:** A usability test with at least three users on one task: a non-revealing task scenario, observation notes of every struggle, and the top three problems written up as interface failures plus one urge to "explain" you resisted.

---

## Intuition

Imagine you're an aeronautical engineer and you've designed a new wing profile. You can simulate it in software, you can reason about lift and drag coefficients, you can run calculations. But at some point you put a scale model in a wind tunnel and you watch where the airflow stalls.

The wind tunnel doesn't care about your intentions. The air doesn't know what the wing was supposed to do. It just flows — or doesn't. And every place it separates from the surface is a piece of data that no amount of theorizing would have reliably predicted. The stall patterns show up in ways that surprise you, and they show up fast, usually in the first few runs. You don't improve the wing by explaining it to the air. You improve the wing.

A usability test is a wind tunnel for interfaces.

You put a real person in front of the thing you built — or sketched, or prototyped — give them a realistic task to accomplish, and watch. You don't guide them. You don't clarify. You don't say "did you notice the button on the left?" The moment you intervene, you've stopped doing a test and started doing a tutorial. You've warmed the air before it enters the tunnel.

What you watch for: hesitation, wrong turns, mouse-hover-and-backtrack, re-reading, confusion faces, long pauses. Every one of those is the interface failing to communicate. The user isn't wrong. The wing is wrong. Your job is to observe, take notes, and resist every instinct that says "just let me show them."

This is the highest-leverage activity in UX. It's also the one most engineers never do, because it feels exposed and uncomfortable — not for the user, but for the designer. You watch something you built confuse people who are genuinely trying. That discomfort is the entire point.

---

## What's actually happening

### You are testing the task, not the person

The framing matters enormously. When you walk into a usability test thinking "I'm testing this user," you will subconsciously look for evidence that the user is doing it wrong. You'll note that they "missed" the button, that they "forgot" to scroll. You'll come out with a write-up that subtly blames the participant.

When you walk in thinking "I'm testing this task on this interface," the same events read differently. The user hovered over the wrong area for eight seconds — that means the right area doesn't look interactive enough. The user tried to click the header — that means the header looks like a button but isn't one. The same observable behavior, interpreted through different frames, leads to completely different design recommendations.

Adopt this rule before every session: **there is almost no such thing as user error. There is only interface failure in disguise.** The exceptions are genuinely rare — occasionally a user has a wildly atypical mental model or is operating far outside the intended context. But treating "user error" as the default explanation is how design teams preserve bad interfaces for years. Every time someone says "users just don't get it," that sentence is confessing that the interface failed to communicate, and then blaming the communicatee.

### The five-user rule — a diagnostic, not statistics

You've probably heard that you only need five users to find most of the problems. This is roughly right, but the reasoning behind it is important because it also explains what this kind of testing is and isn't.

Usability testing at this scale is diagnostic, not statistical. You're not trying to measure the percentage of users who will fail a task in production. You're not trying to generalize to a population with confidence intervals. You're trying to find what's broken. And what's broken tends to be the same handful of big interface failures — unclear labels, invisible affordances, confusing flows — that almost every user stumbles on.

The first user shows you some problems. The second user shows you most of the same problems, plus a couple new ones. By the fifth user, you're watching the same struggles play out again, and you're not learning much new. That's the signal to stop, analyze, and fix before you test again.

This means a round of usability testing can be done in a day. You don't need a lab. You don't need a recruitment agency. You need five people who roughly resemble your target users, 30–45 minutes each, and the discipline to stay quiet.

What five-user testing cannot do: tell you what percentage of users will succeed at a task in the real product. That requires larger samples and controlled study designs. But you almost never need that information at the stage where usability testing is useful. You need to know what's broken, not how broken it is in percentage terms. Fix the big problems first; measure outcomes later.

### Writing task scenarios that don't give away the answer

The scenario is the single most important thing you write before the test. Get it wrong and the whole session is corrupted.

A task scenario tells the participant who they are, what they're trying to accomplish, and why. It sets a goal without prescribing steps. It uses realistic context without telegraphing the solution.

**Bad scenario:** "Use the search bar to find a blue widget and add it to your cart."

This scenario tells the user exactly what interaction to perform and exactly what they're looking for. You haven't tested whether they would find search, whether they'd know what category the product lives in, or whether they'd recognize the add-to-cart mechanism. You've tested whether they can follow instructions, which tells you nothing.

**Good scenario:** "You're redecorating your living room and you want to match a piece of furniture you already have, which has a medium-blue upholstery. You have about $200 to spend on an accent piece. Find something that would work."

The good scenario gives the user a goal and context — both realistic, neither artificial. It doesn't say "use the filter," "use the search bar," or "go to the furniture section." The user has to figure out how to accomplish the goal, which is exactly what you want to observe.

A few rules for scenario writing:

- **State the goal, not the steps.** "Find a therapist who takes your insurance" — not "use the search filters to narrow by insurance."
- **Give realistic context.** Name a plausible reason the user is doing this. Context shapes behavior.
- **Don't use the interface's own labels.** If the feature is called "My Appointments," don't write a scenario that says "check your appointments." Write "you had a meeting last Tuesday and want to review what was discussed." Let the user figure out that "My Appointments" is where to look — or not.
- **Keep it brief.** Two to four sentences. Scenarios that are too long get forgotten mid-task.
- **Make it achievable.** You need the user to be able to succeed or clearly fail within about ten minutes.

### Staying quiet during the session — neutral prompts

The hardest skill in usability testing is not intervening. You will feel the urge. The user will hover over exactly the right area and then move away. They'll be one click from success. You will desperately want to say "look over there." Don't.

There are two kinds of prompts you can offer without corrupting the test:

**Silence.** Wait. Most hesitation is followed by action if you just let it breathe. People often talk themselves through confusion if you give them space.

**Neutral think-aloud prompts.** When things go quiet, or when you can tell the user has something on the tip of their tongue: "What are you thinking right now?" or "What are you looking for?" or simply "Tell me what's going through your mind." These prompts ask the user to externalize their internal state without pointing them anywhere.

What to avoid: "Did you see the menu?" (directing attention), "Does that button look clickable?" (suggesting interpretations), "You almost had it" (evaluating), "Most people go here first" (social proof as guidance), and any question that answers itself if you think about it for two seconds. The test is corrupted the moment the user senses they're supposed to be doing something specific.

You should tell participants at the start: "I want to be clear — we're testing the software, not you. There are no wrong answers. I'm going to stay quiet while you work through things, and I'll ask you to think out loud as much as you can. If you get stuck, that's useful information — please don't assume you're doing it wrong."

That framing does two things: it reduces the social anxiety that makes users guess what you want to see, and it establishes the think-aloud norm.

### Think-aloud protocol

Think-aloud is the practice of asking participants to narrate their thoughts continuously while they work. "I'm looking for the settings... I'd expect that to be in the top right... okay there's a gear icon, I'll try that... hmm, this opened something about notifications, that's not what I wanted..."

Think-aloud is valuable because it gives you access to the user's mental model in real time. When someone clicks the wrong thing and you can see it on screen, you know what happened. But you often don't know why — were they confused about the label, did they misread the layout, did they expect something different? The narration fills the gap.

There's a catch: some people find it genuinely difficult to narrate and perform at the same time, especially on complex tasks. Encourage it but don't interrupt the task to demand it. If someone goes quiet for 30 seconds, a gentle "what are you thinking?" is appropriate. If they stay quiet and you're not seeing confusion, they may just be in flow — don't disrupt it.

Concurrent think-aloud (narrating while doing) is different from retrospective think-aloud (narrating a recording of yourself after the fact). Concurrent is more common and more useful for catching moment-to-moment confusion, but it adds cognitive load. Retrospective is less intrusive but relies more on memory and rationalization. For most novice-level testing, concurrent think-aloud is what you want.

### Moderated vs. unmoderated testing

**Moderated testing** means a researcher is present — in the room, or on a video call — while the participant works. The moderator can ask follow-up questions, clarify the scenario if something was genuinely misunderstood (not the interface — the task itself), and observe non-verbal behavior. The depth of data is higher. The overhead is also higher: scheduling, facilitation skill, potential for moderator bias.

**Unmoderated testing** means the participant works alone, often through a dedicated testing platform, and their screen and audio are recorded. The researcher reviews recordings afterward. The overhead is lower, you can run more sessions in parallel, and participants can test in their natural environment. The tradeoff: you can't ask follow-up questions, you miss non-verbal nuance, and if a participant fundamentally misunderstands the task scenario, no one catches it in the moment.

For a first usability test on a product you're building, moderated is usually the right choice. You'll learn more per session, you'll calibrate your observation skills, and you'll discover things you couldn't have anticipated enough to build into an unmoderated script. As you get comfortable and as your test designs get tighter, unmoderated scales better.

### The fidelity spectrum — paper to production

One of the most liberating things to understand about usability testing is that you don't need to test the finished product. You can test:

- **Paper sketches.** Draw screens on paper, print them out, and have someone interact with them while you "play computer" — swapping out sheets to simulate navigation. This feels absurd until you do it and watch someone confidently point to a thing on a piece of paper and say "I'd click here." Paper tests reveal navigation logic and labeling problems in an afternoon before a line of code is written.

- **Low-fidelity digital wireframes.** Clickable Figma prototypes or simple HTML mockups that simulate flows without polished visual design. Users engage more naturally than with paper. You can test on a real device. Still fast to build and easy to change.

- **High-fidelity prototypes.** Visually polished, closely resembling the final product. Useful when the test is specifically about visual hierarchy, discoverability, or aesthetics. Takes longer to build. Change is more expensive.

- **Staging or production environments.** Testing the real thing, on real data (or realistic test data). The gold standard for accuracy. The danger: if the test reveals a fundamental design problem, it's expensive to fix. Better to have caught it earlier.

Match fidelity to the question you're asking. If you're testing "can users find the setting they need in this menu structure?", paper sketches or simple wireframes are plenty. If you're testing "does this chart visualization communicate the trend clearly?", you probably need a realistic visual. If you're testing "does this checkout flow have confusing error states?", you need a prototype that can produce those error states.

The rule of thumb: **use the lowest fidelity that can reveal the failure mode you're worried about.** Every step up in fidelity costs time. Don't spend that time until the cheaper test has cleared the lower-fidelity questions.

---

## The workflow (copy this)

**Step 1: Define the one task you're testing.**
Be specific. "Test the onboarding flow" is not a task. "A new user needs to connect their bank account and see their first dashboard" is a task. You can test multiple tasks per session but keep the session under 45 minutes — three tasks is usually the max.

**Step 2: Write the task scenario.**
Use the scenario rules above. Goal without steps, realistic context, none of the interface's own labels. Read it out loud to someone who hasn't seen the product. If they ask "what do I do first?", the scenario is fine — the interface is supposed to answer that. If they ask "I'm confused about what I'm even trying to accomplish here?", rewrite.

**Step 3: Recruit five representative users.**
Representative means: people who resemble your actual target users, not your teammates, not your friends who have heard you talk about the product, not people who are too tech-savvy to struggle the way real users will. Guerrilla testing (a coffee shop, a Slack community, a subreddit of your target users) works fine at this stage. You don't need a panel, you don't need screeners with 20 questions. A short screener ("do you currently do X" or "have you used tools like Y") is usually enough.

**Step 4: Set up the observation environment.**
For moderated testing: a quiet space, the device they'll test on, a way to record screen and audio (with consent). Bring a notebook and write longhand observations during the session — typing can distract both you and the participant. If you have a colleague, have them observe silently and take notes while you facilitate. Two observers see more than one.

**Step 5: Brief the participant.**
Before they start: "We're testing the software, not you. There are no wrong answers. Try to think out loud as much as you can — say whatever you're thinking. I'll stay quiet while you work, but I'll occasionally ask what's on your mind. Do you have any questions before we start?"

**Step 6: Read the scenario. Don't help.**
Read the task scenario to the participant or have them read it themselves. Then stop talking. Watch. Note: the timestamp of every hesitation, wrong click, backtrack, or re-read. Note what they say out loud. Note where they look. Do not point. Do not affirm. Do not say "good" when they do something right — that tells them what "right" is.

**Step 7: Keep the discipline of not rescuing.**
This is the hardest step. Your internal voice will say "they're so close" or "they're going in the wrong direction" or "I just need to tell them one thing." Do not. The struggle IS the data. If a participant genuinely cannot complete the task at all and has been stuck for several minutes, you can say "for the purposes of this session, let's move on — I've learned a lot from watching you work through this." That's not rescuing, that's session management.

**Step 8: Note the moment, not the interpretation.**
Write down: "Hovered over 'Resources' tab for 6 seconds, clicked it, immediately hit back button." Not: "Confused by navigation." The observation is the raw material. The interpretation comes later, and it's where you identify the interface failure. If you interpret in-session notes, you'll lose the raw observations and your synthesis will be skewed.

**Step 9: Debrief the participant (briefly).**
After they've finished the task, you can ask two or three open questions: "Was anything surprising to you about how that worked?" or "Was there anything you expected to find but didn't?" This is a short conversation, not another interview — five minutes is plenty.

**Step 10: Write up problems as interface failures within 24 hours.**
While sessions are fresh: consolidate your notes across all participants. For each observed problem, write it in the form "When [user tried to do X], they [observed behavior], because [interface failure]." Not "users got confused" — "users couldn't find the Settings page because the only entry point is the avatar menu and no label or icon distinguishes it from a profile page."

**Step 11: Prioritize the top three.**
Don't try to fix everything from the first round. Identify the three problems that blocked the most users and/or caused the most significant task failure. Fix those. Then test again. Usability testing is iterative — it's not a one-time report.

---

## Produce the artifact

```
USABILITY TEST PLAN + OBSERVATION LOG
======================================

SESSION METADATA
----------------
Date:
Participant #:        (e.g., P1, P2 — don't record identifying info)
Recruiting criteria:  (brief — e.g., "current freelancers who invoice clients monthly")
Test environment:     (moderated remote / moderated in-person / unmoderated)
Fidelity:             (paper / wireframe / prototype / staging / production)
Observer(s):

TASK SCENARIO (copy the exact text you read to the participant)
---------------------------------------------------------------
[Write the full scenario here. Goal without steps. Realistic context.
No interface labels. 2-4 sentences.]

SESSION NOTES (raw observations, timestamped)
----------------------------------------------
[MM:SS] [Exact behavior — what they clicked, said, hovered, re-read]
[MM:SS] [Exact behavior]
[MM:SS] [Think-aloud quote — use quotation marks for direct quotes]
[MM:SS] [...]

INTERVENTION LOG
----------------
Did you resist the urge to help? Y / N
If N — describe what happened and what you said:

DEBRIEF NOTES
-------------
[What the participant said when you asked open questions after the task]

---

POST-SESSION SYNTHESIS (complete after all sessions)
=====================================================

PROBLEM WRITE-UPS (top 3, written as interface failures)
---------------------------------------------------------
Problem 1:
  Observed in:   P1, P3, P5
  What happened: [Exact behavior — "When trying to find X, users Y"]
  Interface failure: [What the interface did or failed to do that caused this]
  Severity:      [High / Medium / Low — did it block task completion?]

Problem 2:
  Observed in:
  What happened:
  Interface failure:
  Severity:

Problem 3:
  Observed in:
  What happened:
  Interface failure:
  Severity:

URGE TO EXPLAIN (document one moment you resisted coaching)
-----------------------------------------------------------
Session #:
What the user was doing:
What you wanted to say:
What you actually did (stayed quiet / asked neutral prompt):
What you learned by staying quiet:
```

---

## Pitfalls

**Pitfall 1: Rescuing — "Let me just show you one thing."**
The tell: A participant hovers near the right answer, hesitates, and starts moving away. You feel compelled to intervene. You might not even say words — a glance toward the screen, a lean forward, a small "mm" can be enough to redirect a user.
Fix: Before the session, write this on a sticky note and put it where only you can see it: "Struggling = data. Silence = data. Help = contamination." If a participant asks "am I doing this right?" — respond with "what do you think?" or "just try what seems natural to you." Never answer.

**Pitfall 2: Testing opinions instead of tasks.**
The tell: Your session includes questions like "what do you think of the homepage?" or "does this layout feel intuitive?" You're asking people to evaluate rather than use.
Fix: Remove all opinion-gathering from the task portion of the session. Save it for the brief debrief, and even then prefer behavioral questions ("was there anything you expected to find that you didn't?") over evaluative ones ("did you like it?"). Behavior during a real task is more honest than an opinion afterward. People are polite. They say "it was pretty easy" and then you watch the recording and they spent four minutes lost.

**Pitfall 3: Giving away the steps in the task scenario.**
The tell: Your scenario says "use the search feature to find a restaurant that delivers after 10pm." It names the feature, implies the filter approach, and practically tells the user where to start.
Fix: Read your scenario and ask: "If I removed the interface entirely, could someone still understand what they're trying to accomplish?" If yes, the scenario is probably goal-level. Then ask: "Does this scenario use any of the same words the interface uses?" If yes, rewrite those words into the user's natural language for the underlying goal.

**Pitfall 4: Recruiting teammates or power users.**
The tell: You scheduled five colleagues, or five users from your active power-user segment, because they were easy to reach and available.
Fix: Your colleagues know the product's domain too well. Power users have already learned to work around the bad parts — they won't struggle where real new users would. Even one session with an unrepresentative participant can distort your analysis if you treat all five sessions equally. Recruit people who match the actual use case, not people who are convenient. Guerrilla methods (coffee shops, communities, short social posts) get you close enough, fast enough.

**Pitfall 5: Blaming the user in the write-up.**
The tell: Your problem write-ups use language like "users missed the button," "the user didn't scroll," "participants didn't read the instructions." These statements locate the failure in the user.
Fix: Rewrite every problem as an interface failure. "Users missed the button" → "The button's color and position failed to attract attention to an action users needed to take." "The user didn't scroll" → "Content below the fold was not signaled — no visual indicator suggested more content existed." Passive "users didn't do X" observations are almost always rewritable as "the interface failed to make X obvious." If you can't rewrite it that way, you may be looking at a genuine edge case rather than a core usability failure.

**Pitfall 6: Cleaning up the write-up until it's polished and vague.**
The tell: Your raw notes said "P2 clicked the wrong thing four times, said 'I have no idea where this is,' and gave up. P4 said 'oh I'd just Google it' and abandoned the task." Your write-up says "some users found the navigation challenging."
Fix: Keep the write-up close to the raw observations. Exact quotes land with stakeholders in ways that paraphrases don't. "Four of five participants could not locate the account settings page within five minutes" is more persuasive and more actionable than "users found navigation challenging." The goal of the write-up is to communicate the interface failure clearly enough that someone who wasn't in the room understands what needs to change and why.

---

## Terms used

- **Usability test** — A structured session in which a representative user attempts a realistic task on an interface while an observer watches and takes notes, to identify where the interface fails to support task completion.

- **Task scenario** — The written prompt given to a usability test participant that describes a goal and realistic context without prescribing the steps or using the interface's own labels.

- **Representative user** — A participant who closely resembles the actual target users of a product — similar domain knowledge, similar context of use, and similar familiarity with the interface type — so that observed behaviors predict real-world behavior.

- **Think-aloud protocol** — A method in which participants are asked to narrate their thoughts and intentions continuously while working through a task, giving the observer real-time access to the user's mental model and decision-making.

- **Moderated testing** — Usability testing conducted with a researcher present (in person or remotely) who can ask follow-up questions, observe non-verbal behavior, and manage the session in real time.

- **Unmoderated testing** — Usability testing in which participants work alone, with sessions recorded for later review; allows parallel sessions and lower scheduling overhead, but removes the ability to probe or intervene.

- **Five-user rule** — The observation that approximately five participants in a single usability test round will reveal the majority of significant usability problems in an interface — not because of statistical power, but because major interface failures tend to be consistent across users and surface quickly. This is a diagnostic heuristic, not a statistical sample size recommendation.

- **User error (reframed as interface failure)** — The recognition that when a user fails to complete a task correctly, the most productive interpretation is that the interface failed to communicate sufficiently — wrong path looked right, right path was hidden, feedback was absent or misleading. Treating "user error" as an explanation for observed failure ends the diagnostic process prematurely.

- **Usability** — The degree to which an interface enables a specific user to achieve a specific goal in a specific context, efficiently and without undue confusion or frustration.

- **Think-aloud prompt (neutral)** — A facilitator utterance that asks a participant to externalize their thinking without directing attention or suggesting an answer — "What are you thinking right now?" is neutral; "Did you notice the button on the left?" is not.

- **Fidelity** — The degree to which a prototype or test artifact resembles the final product in visual polish, interactivity, and content detail; ranges from paper sketches (low fidelity) to production software (high fidelity).

- **Mental model** — The user's internal representation of how a system works — what actions are possible, where things live, what causes what. When the interface's actual structure conflicts with the user's mental model, confusion and errors follow.

- **Demand characteristics** — The tendency of research participants to act in ways they believe the researcher wants to see, rather than behaving naturally. Usability test design and neutral facilitation both aim to minimize demand characteristics.

- **Finding** — A specific, observed problem or behavior from a research session — distinct from an interpretation or recommendation. "The user spent 45 seconds looking for the logout option before abandoning the task" is a finding; "navigation is bad" is a generalization.

---

## Going deeper

**Read:**
- Jakob Nielsen's original papers on discount usability and the math behind the five-user finding are dated but the reasoning still holds. The key insight is that the cost-per-bug-found curve drops steeply and flattens fast — which justifies frequent small tests over occasional large ones.
- Steve Krug's *Rocket Surgery Made Easy* is the most practical book-length treatment of guerrilla usability testing. It's short, concrete, and directly applicable to the kind of testing this lesson covers.

**Practice:**
- Run one session on anything — a competitor's app, an internal tool, any software someone around you uses regularly. You don't need a plan. Give someone a task, stay quiet, and take notes. Do this before you design a formal test.
- Write three task scenarios for a product you're working on. Trade them with a colleague. Have them mark every place the scenario telegraphs the answer or uses the interface's own labels.

**Bridge to Rung 5 — Synthesizing Research Into Personas and Jobs-to-Be-Done:**
You now have raw observation notes from multiple sessions. Each session told you something. But individual sessions are anecdotes — one user's struggle with one task. The next rung is about turning a collection of sessions into something structural: patterns of behavior, recurring goals, consistent mental models. That's synthesis. You'll learn to collapse five sessions' worth of notes into evidence-grounded personas — not demographic caricatures, but behavioral archetypes built from real observation. And you'll learn job stories, the tool for expressing what users are actually trying to get done in a form that constrains design decisions rather than laundering your existing assumptions. The observation data you collected here is the raw material synthesis works from.
