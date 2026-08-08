# The Honest Narrative — Speaking About a Seven-Year Gap Without Inflating It

> Assemble everything this ladder taught you into the artifact that actually gets used in a room: the real Hera OnSite story, an unhedged statement of what you have not shipped, and a live reflex for architecting FIXD's SDK on the spot.

**Tier:** Expert  ·  **Lesson handle:** can-tell-the-real-hera-onsite-story-state-the-gap-unhedged-and-architect-their-sdk-live-without-a-single-inflated-claim

---

## Intuition

Picture a pilot who flew forty hours seven years ago, in a plane with steam gauges — no glass cockpit, no autopilot, no synthetic vision. Then they stopped flying. Not because anything went wrong; life just took them somewhere else for a while. Now they're back at the airfield, applying to fly a modern aircraft with a full glass cockpit, and the interviewer flying the panel across from them wants to know: can this person handle the plane we actually have?

There are three ways this conversation can go. The bad way: the pilot talks like the last seven years didn't happen — describes the steam-gauge panel as if it's still current, and gets caught the moment the interviewer asks about a system that didn't exist in 2019. The worse way: the pilot panics about the gap and tries to paper over it — drops jargon about glass cockpits they read about last week but have never actually touched, and gets caught even faster, because a real pilot's follow-up questions expose secondhand knowledge in about one exchange. The good way — the only way that actually works — is the pilot who says, plainly, before being asked: "My hours are real, but they're old, and they're on a different panel than the one in front of you. Here's exactly what I flew, here's what changed since, and here's how I'd approach the new panel." That pilot is instantly more trustworthy than either of the other two, not because the gap disappeared, but because naming it precisely is the only thing that proves they understand where the line actually is.

You are that pilot. Hera OnSite was real — you designed and built it, you own that. It flew on the 2018 bridge, with class components, before Hooks were stable, years before Fabric or TurboModules or Hermes existed as anything but research notes at Facebook. You have not shipped React Native to production since June 2019. FIXD wants five-plus years of production RN; you have about a year and a half, seven years stale. Rungs 1 through 9 of this ladder existed to make sure that when you say "here's what changed and here's how I'd approach the new panel," it's not secondhand — you've actually sat with JSI, actually written a TurboModule spec, actually thought through a BLE reconnection state machine. This rung is where all of that gets assembled into the three things you'll actually say out loud: the real story, the honest boundary, and the live reflex that proves the boundary doesn't mean you're guessing.

## What's actually happening

Three distinct moves live in this rung, and — same as the security-assessment capstone this format is modeled on — they use the same raw material but require different discipline.

**Move one: telling Hera OnSite as an owned decision, not a résumé bullet.** "I built a React Native app for contractors" is a claim. It's true, but it's flat — it invites no follow-up because it gives the listener nothing to grab onto. The agency-spine version ("I saw → I chose → I did → the team executed → I owned the outcome") forces you to locate the actual decision inside the work: DWM needed contractors in the field to log job progress and generate billing without going back to an office desktop — that's what you *saw*. You *chose* to build it as a dedicated mobile app rather than a mobile-responsive web page contractors would hit from a phone browser, because [Ben: confirm the real reasoning — offline capability at a job site with unreliable signal, native camera/GPS access, or something else]. You *did* the architecture, the UI, and the React Native implementation, integrating against backend systems you also maintained. Since you were one of two engineers on all of DWM's B2B work, "the team executed" is honestly closer to "I executed, with the other engineer covering different surface area" — say it that way rather than implying a team you didn't have. You *owned the outcome* — whatever that outcome concretely was, which is one of the specific gaps below you need to fill in before this story is interview-ready.

**Move two: the unhedged boundary.** This is the single hardest paragraph in the whole ladder to write correctly, because every instinct in your body will try to append a rescue clause to it. "I haven't shipped React Native since 2019, but I've been doing deep TypeScript work the whole time so it's basically the same" is not honesty — it's honesty wearing a disguise, and a competent interviewer hears the "but" coming a mile away and discounts everything before it. The rail here is absolute: state the boundary, stop, and trust the next paragraph — the strengths — to do its own work without leaning on the boundary paragraph for support. Say plainly: you have not shipped a production React Native app since June 2019. You have never shipped Fabric, TurboModules, or Codegen in production — everything you know about the New Architecture is from deliberate study (this ladder), not from shipping it. You do not have five years of production RN against FIXD's stated bar; you have roughly a year and a half, and it's seven years old. That's it. No "but." The sentence that follows this paragraph, in a real conversation, is a different sentence, said with a different breath.

**Move three: the live reflex.** This is where the ladder pays off in real time, in the room, on FIXD's actual system — not a rehearsed monologue but a short silent checklist you run the instant Eric Pate or another interviewer starts describing the AppraisalPRO SDK. Rung 7 taught you how a TurboModule's typed contract crosses the JS/native boundary through Codegen-generated glue. Rung 8 taught you how BLE connection state has to survive permissions prompts, backgrounding, and a scanner that drops out mid-scan. When someone describes "our SDK bridges to iOS and Android scanning code," you should be silently asking: *where does the scanner's connection state live when the JS thread isn't looking — does native code own the BLE session across app backgrounding, or does JS?* *What crosses the boundary on every scan — a full DTC payload each time, or a lightweight event that JS then pulls detail for — and how often does that call happen, because BLE throughput is not free?* *What does the type contract actually promise — is a failed OBD read a typed error the JS layer can branch on, or does it come back as an untyped null the app has to defensively check everywhere?* You don't recite these. You improvise them, live, off the actual thing they describe — because you've built the muscle on invented systems across eight rungs, and a real system is just one more input to the same muscle.

The thing tying all three moves together is the same insight the security-assessment lesson names directly: an unprobed gap reads as hiding, and a named gap makes everything on the other side of the line credible. If you let FIXD discover on their own that your RN experience ends in 2019, it reads as concealment even if you never lied — silence about a gap that size, in a five-plus-year-bar role, is itself a kind of claim. If you say it first, cleanly, the conversation changes shape entirely: now everything you say about JSI, about TurboModules, about BLE lifecycle, lands as "this person did real homework and knows exactly what they don't have live experience with" rather than "this person is hoping I don't ask a hard question."

## The workflow (copy this)

**Step 1 — Pull the real facts, not your memory of them.** Re-read the DWM/Hera OnSite entries directly: Software Engineer, DWM Comprehensive Facility Solutions, Albany NY, Feb 2018–June 2019; one of two engineers responsible for all B2B projects company-wide, architecture/design/system reliability; Hera OnSite, a React Native app that tracks and bills jobs for field contractors; the rest of DWM's stack was React, C# .NET, ASP.NET MVC, SQL Server, Jenkins, IIS, Twilio. The existing draft in S11 of the story bank already has this half-built with `[Ben: confirm ...]` placeholders — use it as your source, don't re-derive from memory, because memory is exactly where inflation creeps in.

**Step 2 — Name the actual decision, not the actual feature.** "I built Hera OnSite" is a feature statement. The decision underneath it is something like "I chose to build a dedicated native mobile app instead of a mobile-web page, because [Ben: confirm — offline job-site capability? native device access? something else]." Find your one real, specific, defensible decision the same way Rung 4 of the security ladder tells you to: not the biggest-sounding claim, the most *owned* one — the one you can explain by naming the alternative you rejected and why.

**Step 3 — Write the STAR/agency-spine story in first person, spoken register.** Situation: what DWM needed and why. Task: what you had to decide. Action: what you built and, critically, what you *didn't* choose to build instead. Result: what's actually true now — including if the honest result is "I don't know how many contractors ended up using it day to day" rather than a triumphant number you don't actually have.

**Step 4 — Write the unhedged boundary paragraph and read it out loud with no rescue clause.** Draft it once with a "but" in it. Cross the "but" out. Read the two versions side by side — the second one should feel uncomfortably plain. That discomfort is the tell that it's working.

**Step 5 — Write the bridge-back-to-strength paragraph as its own separate unit.** This is not a continuation of the boundary paragraph — it stands on its own, after a pause, and it should lean only on things that are true right now: deep current TypeScript and React fluency; Swift+SwiftUI *and* Kotlin+Compose, meaning you can read and reason about both native platforms FIXD's SDK bridges to, which most RN-only candidates cannot do; end-to-end ownership of production systems as one of two engineers, meaning you're used to owning architecture with no safety net; comfortable, current use of AI coding tools to work efficiently, which is a stated FIXD requirement you can speak to honestly and specifically.

**Step 6 — Build the three-question live reflex and rehearse it on a system you did NOT design.** Don't write a canned paragraph about AppraisalPRO's SDK — you don't actually know its internals yet. Write the three questions (state ownership across the JS/native boundary, what crosses that boundary and how often, what the type contract promises on failure) and practice running them cold on some other BLE-adjacent or hardware-adjacent product you can think of, until it's a reflex and not a script.

**Step 7 — Rehearse the whole thing out loud, once, start to finish, and time it.** The STAR story should run under two minutes unprompted. The boundary paragraph should run under thirty seconds and should not speed up nervously at the end — nervous speed-up at the end of an honesty statement is the audible version of the hedge you already cut in Step 4.

## Produce the artifact

Two files, same convention as the security-assessment capstone this rung is modeled on — a story you can say and a checklist you can run live.

**interview-narrative-hera-onsite.md**

```markdown
# Interview Narrative: Hera OnSite and the React Native Gap

## The story (agency spine)

**I saw:** DWM sent contractors into the field for facilities work, and they
had no way to track job progress or generate billing from the job site
itself — only from a desktop back at the office. [Ben: confirm the actual
pain point that made this a priority — was it billing delays, lost job
records, something a client complained about?]

**I chose:** I chose to build Hera OnSite as a dedicated React Native mobile
app rather than [Ben: confirm the real alternative you rejected — a mobile-
responsive web page, an SMS-based workflow, paper forms staying as-is —
and the real reason: offline capability at a job site with unreliable
signal, native camera/GPS access for proof-of-work, something else].

**I did:** I designed and built the app end to end — product decisions, UI
design for a non-technical field user, the React Native implementation, and
the API integration against the backend systems I also maintained as one of
two engineers responsible for all of DWM's B2B work. [Ben: confirm the
billing flow specifically — invoice generation, time tracking, material
logging, or all three — and whether the app needed to work offline at all.]

**The team executed:** [Ben: confirm honestly — was there any other engineer
or designer involved in Hera OnSite specifically, or was this solely you
with the other DWM engineer covering different surface area? Say it exactly
as it was; do not imply a team that didn't exist.]

**I owned the outcome:** [Ben: confirm the real outcome — did it ship to
the App Store and/or Google Play, or was it an internal/enterprise
distribution? How many contractors actually used it? Did it have any
custom native modules, or was it built entirely on what the RN/Expo APIs
of 2018-2019 exposed out of the box? If any of this is genuinely unknown
or unremembered, say that honestly in the narrative rather than guessing.]

## What I have not shipped

I have not shipped a production React Native app since Hera OnSite, which
went into the field between February 2018 and June 2019. Everything after
that — Ghostery, Hook, Doxy.me — was web and desktop work, not mobile. My
independent project, Snowboarding Insights, is a computer-vision and web
platform, not a React Native app. I have never shipped Fabric, TurboModules,
or Codegen-generated native modules in production — what I know about the
New Architecture comes from deliberate, recent study, not from shipping it.
Against a five-plus-year production React Native bar, I have roughly a
year and a half, and it is seven years old.

## What that year and a half, plus since, actually gives me

I felt the old bridge's async-serialization pain firsthand, building a
billing app where correctness mattered — that's not theoretical for me the
way it might be for someone who only read about it. Since then I've stayed
current and deep in TypeScript and React on the web side, I work in
Swift+SwiftUI and Kotlin+Compose — both sides of the native boundary FIXD's
SDK bridges to, which most React-Native-only candidates can't read at all
— and as one of two engineers responsible for DWM's entire B2B
surface, I'm used to owning architecture with nobody to hand it off to. I
also work efficiently with AI coding tools day to day, which is one of the
things the role explicitly asks for.

> **[Ben: calibrate the native claim before you say it out loud.]** Your resume lists Swift + SwiftUI and
> Kotlin + Compose as *skills*, not as shipped production work — so do not let the word "production" attach
> itself to them in the room. Decide now which sentence is true and say only that one: *"I've shipped
> production Swift/Kotlin"* / *"I've built with both but not shipped them commercially"* / *"I can read and
> write both well enough to own the native side of a bridge."* The third is already a strong, rare claim
> against RN-only candidates and needs no propping up. The inflation is what gets caught; the calibration is
> what gets believed.

## How I'd start architecting your SDK (live reflex, not a script)

Three questions I'd actually ask, adapted to whatever FIXD describes about
AppraisalPRO's SDK and scanning code:

1. **Where does BLE connection state actually live** when the JS thread
   isn't looking — does native code own the session across backgrounding
   and app suspension, or does JS, and what happens to an in-progress scan
   if the OS backgrounds the app mid-read?
2. **What crosses the JS/native boundary, and how often** — a full
   diagnostic payload on every scan event, or a lightweight signal that JS
   then pulls detail for on demand? BLE throughput and battery cost aren't
   free, and that shapes the native module's API surface.
3. **What does the type contract promise on failure** — is a dropped
   connection or a failed OBD read a typed error the JS layer can branch
   on cleanly, or does a failure surface as an untyped null the app has to
   defensively guard everywhere it's consumed?

[Ben: if this framework gets run live against something an interviewer
actually describes — in prep, a mock interview, or the real thing — add
one or two lines here showing it applied for real. Keep it grounded, not
hypothetical.]

## Questions to ask them

- Is AppraisalPRO's SDK currently on the old bridge, already migrated to
  the New Architecture, or mid-migration — and if mid-migration, what's
  the interop story between old and new native modules today?
- How does the SDK currently handle a BLE scanner disconnecting mid-read
  in the field — dealer lots are not controlled RF environments, so I'd
  want to understand the existing reconnection and partial-failure story.
- Is the "own the architecture of a greenfield mobile app" part of the role
  a genuine from-scratch rebuild, or an evolution of the existing
  AppraisalPRO codebase — and how much of the current SDK survives that?
- What does the Rails backend / GraphQL boundary look like today, and how
  much of my day-to-day would be native-module work versus app-layer work?
```

**live-reflex-drill.md** — a short standing checklist, kept separate so it can be rehearsed on its own against systems you didn't design:

```markdown
# Live SDK Reflex Drill

Run silently, in order, the moment anyone describes a hardware-bridging
mobile SDK:

1. Where does native state outlive JS — what survives backgrounding,
   app kill, permission re-prompts?
2. What crosses the JS/native boundary, in which direction, how often,
   and how large is the payload each time?
3. What does the type contract promise on the failure path, not just
   the happy path?

Practice targets before the interview: [Ben: pick 2-3 real BLE- or
hardware-adjacent consumer apps you use — a fitness tracker, a smart-lock
app, a car-diagnostic app — and run the three questions on each from
observed behavior alone, out loud, until it takes under twenty seconds.]
```

## Pitfalls

**Letting "I owned the outcome" imply App Store distribution you can't confirm.** If Hera OnSite was internal/enterprise distribution rather than a public App Store or Play Store listing, that is a materially different claim from what FIXD's "experience shipping to the App Store and Google Play" bullet is asking for. Do not let the sentence blur the two. Confirm the real distribution channel before this story goes anywhere near an interview.

**Turning "I read the Fabric and TurboModule docs closely" into "I've worked with Fabric."** You did real, disciplined study across Rungs 3, 4, and 7 — that's genuinely worth something, and it's genuinely different from production experience. Keep the verb honest: "I've studied," "I understand," "I could implement," never "I've shipped" or "I've worked with" for anything after June 2019.

**Writing the boundary paragraph and then softening it live under pressure.** The paragraph on the page can be perfectly unhedged and still get a "but I do have..." tacked onto the end verbally, in the room, because the silence after an honest boundary statement feels unbearable. Rehearse sitting in that silence. It is doing work. Let the interviewer ask the next question instead of racing to answer one they haven't asked.

**Treating the live reflex as three questions to recite verbatim.** If you deliver the exact three sentences above regardless of what FIXD actually describes, it reads as rehearsed the moment their system doesn't quite match the wording. The questions are a checklist for your own thinking, not a script for your mouth — let the actual phrasing come out different every time you run it.

**Picking the "team executed" framing when there was no team.** DWM was two engineers. If Hera OnSite was entirely yours with the second engineer covering unrelated surface area, say exactly that. Implying a mobile team that didn't exist is a small inflation that a single follow-up question ("who else worked on it?") exposes instantly.

**Fabricating usage numbers because "a lot of contractors used it" sounds better than "I don't actually know."** If you don't remember or never tracked how many contractors used the app, the honest result is "I don't have a number — my visibility ended at shipping the app and the backend integration." That's a complete, credible sentence. An invented number is a landmine you're planting under your own feet for the follow-up question.

**Overcorrecting the boundary into false modesty about what you DO know now.** Naming the gap honestly does not mean underselling nine rungs of real, current, deliberate study. You have not shipped the New Architecture — say that plainly. You also genuinely understand it at a level most people who haven't touched RN in years do not — say that plainly too, backed by the specific artifacts you built in Rungs 3 through 9.

## Terms used

**Agency spine** — the narrative structure this ladder's story bank uses: I saw (the situation) → I chose (the decision, first person) → I did (my execution) → the team executed (execution honestly attributed, singular if it was singular) → I owned the outcome (what's actually true now, stated plainly).

**Unhedged boundary statement** — a plain declaration of what you have not done, with no "but" or "however" rescue clause appended. The credibility comes from the statement standing alone.

**Live reflex** — a short, memorized *checklist of questions*, not a memorized *answer*, that you run against whatever a real system turns out to be, improvised in the room rather than recited.

**Confirm placeholder** — `[Ben: confirm the real ...]`, marking a fact this guide does not know and will not invent. A placeholder left in a rehearsal draft is an instruction to go find the real answer, not to fill it with something plausible.

## Common misconception

> "If I name the gap first, I'm just handing the interviewer a reason to reject me — better to let my strong current skills speak for themselves and hope the RN-recency question doesn't come up."

The opposite is true, and it's the whole reason this rung exists. A five-plus-year bar on a job posting is a stated filter, not a guaranteed hard stop — companies interview candidates who don't perfectly match the posted bar all the time, especially when other signals (architecture ownership, both native platforms, deliberate recent study of exactly the tech they use) are strong. What actually disqualifies a candidate in the room is not the gap — it's the *discovery* of a gap they tried to hide, because that reads as a character signal about everything else they said. Naming it first converts a landmine into a demonstration of judgment.

## Check yourself

<details>
<summary>Say the STAR/agency-spine version of the Hera OnSite story out loud, unscripted, in under two minutes. Where did you slow down or reach for a placeholder you haven't actually filled in?</summary>

If you slowed down anywhere, that's the sentence that needs a real fact behind it before this goes near an interview — go find it (memory, old code if you still have it, a former DWM colleague) rather than smoothing over it with vaguer language.
</details>

<details>
<summary>Say the "what I have not shipped" paragraph out loud. Did your voice speed up, or did you add anything after the last sentence before pausing?</summary>

Speeding up or adding an unplanned coda is the nervous-system version of a hedge. Practice sitting in the silence that follows the paragraph — let the interviewer ask the next question.
</details>

<details>
<summary>Pick a hardware-adjacent app you didn't design (a smart-lock app, a fitness tracker) and run the three-question live reflex on it from observed behavior alone. Did all three questions apply cleanly, or did you have to force one?</summary>

If a question didn't fit, that's fine — the reflex is meant to adapt, not to apply identically everywhere. What matters is whether you could ask a sharper, more specific version of it about that particular system, live.
</details>

## TL;DR

Tell the real Hera OnSite story using the agency spine, grounded only in verified DWM facts, with every unknown honestly marked as a placeholder rather than invented. State the boundary — no production React Native since June 2019, no Fabric/TurboModules/Codegen shipped, roughly a year and a half against a five-plus-year bar — flatly, with no rescue clause. Bridge back to genuine current strength: deep TypeScript/React, both native platforms via Swift and Kotlin, real end-to-end ownership, current AI-tooling fluency. Then run the live three-question reflex — native state ownership, what crosses the boundary and how often, what the type contract promises on failure — as improvisation on whatever FIXD actually describes, not as a script. The named gap is what makes everything else credible.

---

**Cross-links:** Interview Stories (S10 and S11 hold the source DWM/Hera OnSite material this rung builds on) · Interview Tact (hedging vs. conviction, hard truths about yourself, real-time tact under pressure all apply directly to delivering this narrative) · [Rubric](../rubric.md)
