# L03 — Interview Users Without Leading Them

> **The question shapes the answer before anyone opens their mouth**: ask "would you use a bulk-import feature?" and you will get a polite yes; ask "walk me through the last time you had to get a bunch of records into a system" and you will get gold.

**Tier:** Novice  ·  **Lesson handle:** A five-question open past-behavior interview script with probes, plus one user statement labeled as finding vs. feature request with the real problem excavated from under it.

---

## Intuition

Picture an archaeological dig. The site holds real artifacts — the user's actual behaviors, frustrations, and workarounds. Your job is careful excavation: small brushes, slow passes, nothing disturbed. But if you show up with a metal detector tuned to a specific signal — "I'm looking for evidence that bulk import is a good idea" — you will find that signal everywhere, because the ground will seem to vibrate whenever you sweep near it. That is not the artifact. That is the detector lying to you.

Leading questions are the metal detector. Every time you ask "wouldn't it be easier if you could do this in one step?" or "do you think a dashboard would help?" you are not listening to the ground — you are broadcasting your hypothesis and waiting for the earth to agree. Humans are extraordinarily good at agreeing. We read social cues, we want to be helpful, we sense that the interviewer has a preferred answer, and we give it to them. Social psychologists call this **demand characteristics**: the experimental setup itself teaches participants what response is expected. User interviews have the same failure mode. The person across from you is not being dishonest — they are being human.

The antidote is to stop pitching and start excavating. You arrive with open holes, not predetermined shapes. You ask about things that already happened — past behavior, not imagined futures — because people remember what they actually did with reasonable accuracy, but they are terrible at predicting what they will do. You probe past the first answer because the first answer is usually rehearsed, polished, socially safe. The real artifact is two or three layers down. You shut up for longer than is comfortable. You write down the user's exact words, not your paraphrase of them, because your paraphrase is already interpretation. And when the user says "I wish I could just click one button to do it all," you do not write down "user wants a bulk action button." You write down what they said, and then separately you ask: what problem makes them want that button? That problem — not the button — is the finding.

---

## What's actually happening

### The spectrum from open to leading

Questions do not fall into two clean buckets labeled "open" and "leading." They sit on a spectrum, and you can contaminate an otherwise open question with a single word.

At the open end: "Tell me about the last time you had to reconcile your expense reports." No assumption about difficulty, no framing, no hint at what a good answer looks like. The person can go anywhere.

One notch tighter: "Walk me through what you do when you have a lot of expenses to reconcile." The word "when" assumes it happens; "a lot" introduces a quantity frame. Still mostly open, but you've nudged.

Tighter still: "What's frustrating about reconciling expenses?" Now you've presupposed frustration exists. Anyone who doesn't find it frustrating will feel faintly rude saying so.

At the leading end: "Wouldn't a one-click reconciliation save you a ton of time?" This is a pitch pretending to be a question. The only graceful answer is yes. You have learned nothing except that the person is polite.

Your goal is to stay as close to the open end as possible, especially early in an interview. Once someone has offered a specific frustration unprompted, you can get more specific in your probes — but you follow their lead, not yours.

### Past behavior vs. hypothetical

This is the single most important distinction in user interviewing, and it is worth understanding why it works.

When you ask someone "would you use this feature?" you are asking them to simulate a future version of themselves in a context they cannot fully imagine. People are poor simulators of their own future behavior. They over-estimate how often they will exercise, under-estimate how often they will procrastinate, and confidently predict they will use features that they never touch after launch. This is not lying — it is the honest limitation of human self-knowledge about future behavior.

When you ask "tell me about the last time you did X," you are asking them to remember something that actually happened. Memory is imperfect, but it is anchored to real events: real friction, real workarounds, real decisions. The person reconstructs what they did, what slowed them down, what they tried first, what they gave up on. That is actual signal.

The practical transformation is mechanical. Take any hypothetical question and convert it to a past-behavior question by finding the behavior underneath it.

- Hypothetical: "Would you find it useful to get a daily summary email?"
- Past-behavior: "Tell me about the last time you wanted to know what had changed overnight. What did you do?"

- Hypothetical: "Do you think you'd share reports with your manager more if it were easier?"
- Past-behavior: "Think back to the last time you shared a report with someone. Walk me through how that went."

The past-behavior version may not answer your exact question. That is the point. Your exact question was a hypothesis. You are here to learn what is actually true, which may be different.

### Probing past the first answer

The first answer to a user interview question is almost always a surface answer. It is the answer the person has rehearsed — the thing they tell themselves and others, the summary. It is not wrong, but it is not complete.

Probes are follow-up questions designed to go one level deeper. A good probe is still open, still non-leading, and anchored to something the person just said. The most reliable probes are also the simplest:

- "Tell me more about that."
- "What do you mean by [word they just used]?"
- "And then what happened?"
- "How did that feel?"
- "Why did you decide to do it that way instead of another way?"
- "What did you do next?"
- "Has that ever gone differently? Tell me about a time it did."

The pause is also a probe. If you let silence sit for three seconds after someone finishes a sentence, they will almost always say something more — often the thing that was underneath the first answer.

What you are listening for in the probe layer: specific moments of friction, workarounds the user invented, places where they stopped and did something else, places where they asked someone for help, places where they gave up. These are the artifacts. The surface answer describes the ideal case; the probed answer reveals the actual case.

### Why "do you like this?" produces flattery, not usability data

If you show a user an interface and ask "do you like it?" you are asking them to evaluate your work as a social act. Most people will say something positive, because saying "I think this is ugly and confusing" to someone who clearly made it is uncomfortable. The ones who are brutally honest are giving you taste opinions, not usability data. Neither response tells you whether users can accomplish their goals.

Even reframed as "what do you think of this design?" the question is still evaluation-seeking. You are asking the user to become a critic. Users are not trained critics of interface design. Their critical opinions are not reliable predictors of whether they will struggle or succeed.

What you want instead is to watch them attempt a real task and observe where they slow down, where they look for something they cannot find, where they click the wrong thing, where they give up. That is rung 4 — usability testing. But even in a research interview, you can replace "do you like this?" with "tell me about a time you tried to do [the thing this feature supports]. What did you do first?"

If you must show something to a user mid-interview — a concept, a rough sketch, a flow description — describe it neutrally and ask them to walk you through what they would expect to happen, not whether they approve of it.

### Finding vs. feature request

This is where most engineers get derailed, because feature requests feel like data. A user said they want it. That seems clear.

A **feature request** is a proposed solution. When a user says "I wish I could export everything to Excel in one click," they have handed you a proposed implementation. It is a clue, not an answer.

A **finding** is an observed problem. Behind every feature request is a finding waiting to be dug out. The user who wants one-click Excel export is telling you something about a gap between their current experience and the outcome they need. What gap? You have to ask.

The excavation goes like this. User says: "I just want a way to export everything at once." You say: "Tell me about the last time you needed to get data out. What were you trying to do with it?" They say: "I have to send a monthly summary to my director. I end up copying tables one by one and pasting into a spreadsheet. It takes me an hour." Now you have a finding: users manually reconstruct aggregate data for reporting, spending significant time on a mechanical task that produces no value beyond the report itself.

The finding is richer than the feature request. The feature request constrains you to one solution. The finding opens a design space: maybe you build the export button, maybe you build a reporting feature, maybe you build a direct integration with the tool they're pasting into, maybe you build a scheduled email. You cannot see those options if you take the feature request as an order.

Write down user statements in two columns. Left column: what they said, verbatim. Right column: the problem underneath it, as a finding written in your words. The right column is interpretation — mark it clearly so you know what is observation and what is inference.

### Capture words, not interpretations

This deserves its own paragraph because it is easy to skip in the moment. When you are interviewing someone, your brain is constantly trying to translate what they say into your existing concepts. User says "the thing keeps getting stuck." Your brain hears "the interface hangs during loading." You write down "loading lag issue." You have already lost information: you do not know if the user means loading, or a confusing state where they don't know what to do next, or an actual technical freeze, or something else entirely.

Write down "the thing keeps getting stuck" with quote marks. Use their vocabulary. Ask them what they mean by "stuck." The goal is to arrive at synthesis with a set of raw observations in the user's own language, not a set of pre-interpreted summaries. The interpretation step comes later, deliberately, with the full picture in front of you.

### Calibration: why six honest interviews beat a thousand-question survey

There is a common pull toward large-sample validation. "We need statistical significance." This is appropriate for some kinds of research, but for discovery-phase qualitative research — the kind that answers "what problems do people actually have?" — it is the wrong tool.

Six well-run interviews with representative users will surface the major behavioral patterns in your target population. Not all of them — but the dominant ones, the ones worth designing for. You will hear the same core frustrations repeat from different angles. You will see the same workarounds. The themes emerge quickly. A thousand-question survey will tell you what percentage of people check a box labeled "sometimes frustrating" — it will not tell you what the frustration actually is, what triggers it, what they do about it, or what it costs them.

This is especially important in enterprise and B2B contexts. If you are building for insurance adjusters, you do not need a thousand of them. You need six. Not a thousand-question survey sent to the adjusters mailing list — six real conversations with people who do that job every day, each lasting forty-five minutes to an hour, each probed carefully. Enterprise access is hard. Six is achievable. Six is enough to start.

The caveat: six interviews are enough to generate hypotheses and identify major themes. They are not enough to validate market size, segment frequency distributions, or statistical claims about the population. Know what question you are trying to answer before you decide how much research to do.

---

## The workflow (copy this)

**Before the interview**

1. Write your research questions — not interview questions, but the things you genuinely want to understand. Example: "How do insurance adjusters currently track the status of open claims? Where does that break down?" These are internal. They drive your script but never appear verbatim.

2. Convert each research question into one to two open past-behavior questions. Test every question: does it ask about something that already happened? Could someone answer it with "no, actually I do it differently"? If yes, it is a good question. If the only honest answer is "yes" or "that sounds useful," rewrite it.

3. Write two to three probes per question. You will not use all of them — they are insurance for when the first answer is thin.

4. Write a brief opening script. Thank the person. Remind them you are studying them, not testing them. Remind them there are no wrong answers. Tell them you may take notes. Ask permission to record if you plan to.

5. Write a closing. Thank them, ask if there is anything they expected you to ask that you did not, leave your contact info for follow-up.

**During the interview**

6. Start with warm-up questions that are easy and establish rapport. Ask them to describe their role, a typical day, how long they have been in this role. Do not start cold with your hardest research question.

7. Ask your prepared questions one at a time. Do not read robotically — internalize the spirit and ask naturally.

8. When someone gives a surface answer, probe. Use silence. Use "tell me more." Use "what do you mean by X." Use "and then what happened."

9. Write down their exact words for anything that sounds like a finding or a feature request. Put quotes around verbatim phrases. Do not paraphrase in the moment.

10. Do not pitch your idea. Do not explain what you are building. Do not respond to their frustrations with "oh, that's exactly what we're solving!" Nod, say "that's helpful," and move on.

11. If they offer a feature request, note it and probe for the problem underneath: "What would that let you do that you can't do now?" or "Tell me about a specific time that limitation caused a problem."

**After the interview**

12. Within an hour, write up your notes while memory is fresh. Mark verbatim quotes. Note your own interpretations separately.

13. For each user statement, decide: is this a finding (observed behavior, stated problem, workaround, breakdown) or a feature request (proposed solution)? Both are valuable. Keep them in different columns. For every feature request, write down your best current hypothesis of the finding underneath it.

14. After five or six interviews, look across your notes for patterns. What frustrations repeated? What workarounds appeared more than once? What findings cluster together? These clusters become the inputs to synthesis at rung 5.

---

## Produce the artifact

The artifact for this lesson is two parts: (1) a five-question interview script with probes, and (2) a worked example of one user statement labeled as finding vs. feature request with the problem excavated.

Below is a template. Fill in your own research context.

```
INTERVIEW SCRIPT — [Product Area / Research Question]
Interviewer: ___________________  Date: ___________________
Participant role: ___________________

--- OPENING (say this out loud) ---
"Thanks for making time. I'm trying to understand how you [brief neutral description of the domain,
e.g., 'manage your caseload day to day']. I have no agenda about what I find — I'm just
here to learn from you. There are no right or wrong answers. If anything I ask is unclear
or you'd rather not answer, just say so. Okay if I take notes?"

--- WARM-UP ---
Q0: "Can you describe your role and a typical day?"
  [Listen. Do not probe hard here. Just establish context.]

--- CORE QUESTIONS ---

Q1: [Open past-behavior question about the primary activity you're studying]
Example: "Tell me about the last time you had to [core task]. Walk me through what you did."
  Probe A: "And then what happened?"
  Probe B: "What made you decide to do it that way?"
  Probe C: "Has it ever gone differently? Tell me about a time."

Q2: [Open past-behavior question about a suspected friction point]
Example: "Think about a recent time when [task] took longer than you expected. What was going on?"
  Probe A: "What did you do to deal with that?"
  Probe B: "How often does something like that happen?"
  Probe C: "What do you do when that happens and you're short on time?"

Q3: [Open past-behavior question about workarounds or outside tools]
Example: "Are there things you do outside of [the main system] to help you with [domain]?
  Tell me about one."
  Probe A: "Why that approach instead of doing it inside [the system]?"
  Probe B: "What would have to be true for you not to need that?"

Q4: [Open past-behavior question about collaboration or handoffs]
Example: "Tell me about the last time you had to share information about [domain] with
  someone else. How did you do it?"
  Probe A: "How did they receive it? Did it get what you needed from them?"
  Probe B: "What would have made that easier?"
  [Note: "What would have made that easier?" is mildly leading but acceptable after a
  concrete story has already been told. Do not use it cold.]

Q5: [Open past-behavior question about a breakdown or mistake]
Example: "Tell me about a time [domain task] went wrong or produced a result you
  weren't happy with. What happened?"
  Probe A: "What did you do when you realized something was off?"
  Probe B: "Looking back, what do you think caused it?"

--- CLOSING ---
"Is there anything you expected me to ask about that I didn't? Anything else you think
is important for me to understand about how you work?"
[Thank them. Share your contact info.]


--- FINDING VS. FEATURE REQUEST WORKSHEET ---

User statement (verbatim, with quotes):
"_____________________________________________"

Classification: [ ] Finding   [ ] Feature request

If feature request — what problem is it solving? (your hypothesis, clearly marked as inference):
  Underlying problem: _______________________________________________

  Probe you asked to excavate it: ___________________________________

  What they said in response (verbatim): "___________________________"

  Finding derived: _________________________________________________
  [Write this as: "Users [verb] [thing] in order to [goal], but [breakdown]."]
```

Worked example:

```
User statement (verbatim):
"I just want one button that sends the whole status report to everyone who needs it."

Classification: [X] Feature request

Probe asked: "Tell me about the last time you sent a status report. Walk me through what you did."

What they said: "I go into the system, I pull the claim list, I filter it down, I screenshot
the table because the export doesn't format right, I paste it into an email, I go find the
adjuster group email, I add the supervisor, I send it. It's like ten steps. I do it every
Monday morning."

Finding derived:
"Users manually reconstruct and format claim-status data each week in order to brief their
supervisors, but the system offers no report-generation or direct-send path, so they piece
together screenshots and emails — a ten-step ritual that takes meaningful time and produces
a brittle, non-interactive artifact."

Note: the feature request (one button) is one possible solution. Other solutions include
a scheduled digest, a live shared view, a better export format, or an in-system briefing
module. The finding keeps all of them on the table.
```

---

## Pitfalls

**Pitfall 1: Leading the witness**
The tell: your interview questions contain the answer. "Don't you find it annoying when X happens?" "Wouldn't it be faster if Y were possible?" You get enthusiastic agreement, learn nothing.
Fix: Before each question, ask yourself: is there a wrong answer to this? If the question only works if the user says yes, rewrite it as a past-behavior question that lets them describe whatever actually happened.

**Pitfall 2: Asking hypotheticals**
The tell: questions start with "would you," "could you imagine," "do you think you'd ever," "how often would you." The answers are confident and useless — people predict their own behavior poorly.
Fix: Translate every hypothetical to a past anchor. "Would you use X?" becomes "Tell me about the last time you needed to do [the thing X would support]. What did you do?"

**Pitfall 3: Stopping at the first answer**
The tell: you ask a good question, get a one-sentence answer, and move to the next question. Your interview is a list of thin surface impressions.
Fix: Treat every first answer as an opening, not a complete response. Use one probe minimum. Let silence do work. "Tell me more" is almost always the right move.

**Pitfall 4: Asking "do you like this?"**
The tell: you show a design or describe a feature and immediately ask for approval. You get flattery or hedged positivity that you will later mistake for validation.
Fix: Remove the word "like" from your interview vocabulary. If you must reference a concept, ask: "What would you expect to happen if you tried to [do the thing this supports]?" or "Tell me about the last time you needed to do something like this."

**Pitfall 5: Taking feature requests as orders**
The tell: you leave the interview with a list of "things users want" and treat it as a backlog. You build the features. Users still struggle with the underlying problem, or don't use the features at all.
Fix: Every feature request gets a corresponding probe: "What would that let you do?" or "Tell me about a specific time that limitation caused you a problem." Write the finding underneath the request. Design to the finding, not the request.

**Pitfall 6: Pitching your idea mid-interview**
The tell: a user describes a problem and you say "oh interesting — we're actually building something that does exactly that, let me tell you about it." The rest of the interview is contaminated. The user now wants to help your idea succeed.
Fix: When users say something that maps to your hypothesis, suppress the urge to confirm. Say "that's really helpful to hear" and continue excavating. Keep your idea out of the room entirely until after the session.

---

## Terms used

- **Open question** — A question with no embedded answer, framed to let the respondent describe whatever is true for them. "Tell me about the last time X happened" is open. "Wasn't X frustrating?" is not.

- **Leading question** — A question that implies or suggests a preferred answer, or presupposes something the user has not stated. Contaminates the data by prompting social agreement rather than honest recall.

- **Hypothetical question** — A question asking the user to imagine a future scenario and predict their own behavior. Produces unreliable data because people are poor predictors of their own future behavior.

- **Past-behavior question** — A question anchored to something that already happened. Asks the user to remember and describe real events, which is more accurate than predicting hypothetical futures.

- **Probe** — A follow-up question or prompt designed to go one level deeper into an answer the user just gave. Usually brief and open: "Tell me more," "And then what?", "What did you mean by X?"

- **Finding** — An observed behavior, stated problem, workaround, or breakdown discovered through research. A finding describes something that is actually happening. It is distinguished from interpretation by being anchored to direct observation or quoted user statements.

- **Feature request** — A proposed solution offered by a user. Not a finding in itself — it is a signal that a problem exists, and the problem must be excavated through probing. Taking feature requests as design orders skips the step of understanding what problem they are solving.

- **Demand characteristics** — The tendency of research participants to respond in ways they perceive as expected or desired by the researcher. In user interviews, this means users will often agree with leading questions or say what they think the interviewer wants to hear, even without conscious intent to deceive.

- **User interview** — A structured or semi-structured one-on-one conversation with a representative user, aimed at understanding their goals, behaviors, mental models, and problems. Distinct from a usability test, which observes task performance rather than gathering self-reported behavior and experience.

---

## Going deeper

**Read:**
- The classic treatment of past-behavior questions and finding-vs.-feature-request comes from the Jobs-to-Be-Done literature. Bob Moesta and Chris Spiek's work on the "demand-side sales" interview is worth reading for its ruthless focus on excavating the causal mechanism behind a purchase or adoption decision.
- Erika Hall's *Just Enough Research* is the most practical short book on qualitative research for designers and engineers. Her chapter on interviewing covers the same principles here with different worked examples.

**Practice:**
- Run a five-minute interview with a colleague about anything — how they make coffee, how they plan their week. Your only constraint: no leading questions, no hypotheticals, at least one probe per answer. Record it and listen back. Count every leading word.
- Take five real feature requests from your backlog or a recent Slack conversation. For each one, write the finding you believe is underneath it and the probe you would use to confirm or disprove it.
- Write your interview script using the template above for a real product area you work in. Before conducting it, share it with someone who was not involved in writing it and ask them to highlight any question that could only be answered "yes" or that contains an embedded assumption.

**Bridge to Rung 4:**
Interviews surface what users tell you about their behavior. The next step is watching their behavior directly — which is more honest, because people do not always know what they actually do or struggle with. At rung 4 you will run a cheap usability test: five representative users, one realistic task, you stay silent, every confusion treated as an interface failure rather than user error. The skills transfer directly. Staying quiet in an interview prepares you for the harder discipline of staying quiet while someone struggles with something you built.
