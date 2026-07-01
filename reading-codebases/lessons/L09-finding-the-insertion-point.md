# Finding the Insertion Point Without Reading Everything

> **The expert move**: Land in a 100k-line repo you've never seen and locate exactly where a change belongs within hours — not by reading everything, but by triangulating several cheap signals that converge on one small region.

**Tier:** Expert  ·  **Lesson handle:** An insertion-point claim for a real change in a large unfamiliar repo: the exact file and function, the signals that triangulated it, the smallest pattern-fitting change, and an explicit list of what you chose not to understand.

---

## Intuition

Imagine a detective called to a large office building after hours. Something happened on one of the floors, in one of the hundreds of rooms. The detective does not start at room 101 and methodically work through every door. That would take days, and the trail would go cold. Instead, they take three cheap clues — a security badge swipe log showing which floor, a coffee-ring stain on the elevator button for the 7th, a voice memo from a witness describing a window facing east — and triangulate. Three independent signals pointing at the same room. They walk directly there.

That is how expert engineers navigate large unfamiliar codebases. The repo is the building. Your change is the room. You are not here to read every file. You are here to triangulate.

The beginner reads. The intermediate engineer traces. The expert triangulates: they take the cheapest available signal from each of the five domains they've built up across rungs 1–8 — search, trace, data-flow, tests, and history — and they let those signals converge on a small region. When two independent signals point at the same file, and a third confirms it, that is enough. They stop broadening and start narrowing. They write down a claim — "the change goes here, for these reasons, touching these collaborators, ignoring everything else" — before touching a single line of code.

This lesson is about developing the discipline and the sequencing to do that reliably under pressure.

---

## What's actually happening

### Triangulation — five cheap signals, one small region

No single technique from the prior rungs is decisive on its own when you're cold-reading a large system. Search gets you a foothold but not a location. Tracing gets you into the right module but not the right function. Data-flow tells you the boundary but not the exact seam. Tests confirm you've got the right spot but don't get you there. History tells you the shape and the owner but is noisy if the file churns. What makes the expert approach qualitatively different is that you treat these five techniques not as sequential chapters but as five cheap parallel probes, each of which contributes one arrow pointing toward a region. When enough arrows cluster in one place, you stop searching and start claiming.

**Signal 1: Search for a user-visible foothold.** A user-visible string — an error message, a route path, a config key, an event name — is the cheapest bridge from a symptom description to code. You are not trying to find the answer with this search. You are trying to find a handhold: one file, one function, one data shape that is close enough to the territory you care about that you can orient from it. The search result is the first arrow.

**Signal 2: Trace inward from the nearest entry point.** From the foothold, you trace one level outward to locate the nearest entry point (route handler, CLI command, queue subscriber), then trace inward at controlled altitude — step over boilerplate, step into the load-bearing call, sketch two or three hops. You are not trying to understand the whole call graph. You are trying to locate which layer and which module the change lives in. The sketch is the second arrow.

**Signal 3: Follow the data to the boundary.** Ask: what data structure does this change touch, create, or transform? Where is it defined? Who else reads or writes it? Tracing the data shape — not the calls, the shape — often reveals the exact seam where your change needs to happen, because the seam is almost always at a boundary where the data crosses from one layer to another or changes its representation. The data boundary is the third arrow.

**Signal 4: Confirm with a test probe.** Find the test file that covers the behavior nearest to what you're changing. Run it. Then break the code at the function you suspect is your insertion point — rename it, return a wrong value, throw — and watch whether the test fails. If the test fails exactly where you expect, you have confirmed the location. If the test doesn't fail, you are in the wrong place. The probe is the fourth arrow, and it is the most honest of the five because it fails loudly when it's wrong.

**Signal 5: Check history for owner and shape.** A quick `git log -n 20 --oneline` on the file you suspect, and `git blame` on the function, tells you two things: who owns this area (and therefore whose mental model you're working inside), and whether this file has been touched recently with related changes. If the last three commits to this file are from a single author and all say "add support for X feature," and you're adding X+1, you have confirmation you're in the right neighborhood. The history is the fifth arrow.

When three or more of these arrows point at the same function in the same file, you have your insertion point. Stop searching.

### Ruthless scoping — building just enough model to act

The failure mode at this rung is not ignorance. It's over-reading. Engineers who have developed genuine skill at tracing and data-flow (rungs 5 and 6) can spend hours deepening their understanding of adjacent systems that have nothing to do with the change at hand. The middleware stack is fascinating. The caching layer is subtle. The auth module has an interesting design. None of that matters right now.

Ruthless scoping means making explicit decisions about what you are not going to understand. Not accidentally leaving things unread — deliberately deciding: "I don't need to know how the rate-limiter works for this. I don't need to understand the serialization pipeline for this. I don't need to follow this import into the third-party library." These are not laziness. They are professional judgments about what is load-bearing for this specific change.

The mental move is: at every branch point while reading, ask "does this path cross my insertion point?" If the answer is probably not, assign it to the ignore list, write it down, and move on. The ignore list is not a list of things you failed to understand. It is evidence of scoping discipline.

A corollary: it is fine — good, even — to have a partial mental model. You do not need to understand the whole system to change one part of it safely. You need to understand the insertion point, its immediate collaborators, the contract it must satisfy, and the blast radius of your change. That is a small, bounded thing to understand even in a large system.

### The kind of change — pattern-fitting, not greenfield-ideal

Every engineer who has spent time with well-designed systems can imagine a better version of the code they're reading. The abstraction that would make this cleaner. The interface that would make this more testable. The naming that would make this more legible. Those instincts are valuable and should be respected — and they are not relevant to landing a change in an unfamiliar codebase under time pressure.

A pattern-fitting change is the smallest change that:

1. Solves the actual stated problem.
2. Conforms to the existing conventions, naming patterns, layering decisions, and error-handling idioms of the surrounding code.
3. Lives at the layer where the problem actually belongs, according to how this codebase defines that layer — not how you would define it.
4. Has a blast radius you can enumerate.

A greenfield-ideal change is what you'd write if you were designing this system from scratch today. It is frequently larger, touches more files, requires refactoring things that currently work, and relies on the surrounding code being shaped differently than it is. In a repo you've been on for six months and own, greenfield-ideal is sometimes worth pursuing. In a repo you've been in for three hours and are not the primary owner of, it is almost always the wrong call. It costs more, breaks more distant things, and requires a level of system understanding you don't yet have.

The heuristic: find the function that does something similar to what you need. Look at how it is shaped, what it calls, what it returns, how it handles errors, what it names its variables. Write your code to look like that code. Not because it's perfect, but because the person who reviews your change will recognize the pattern, the tests that cover the surrounding code will apply the same constraints to yours, and you will not accidentally fight the codebase's assumptions.

There is a spectrum here. On one end: read-it-all, build a complete model, design the ideal change. This is thorough, slow, and appropriate when you own the codebase and have the time. On the other end: triangulate fast, scope ruthlessly, make the smallest pattern-fitting change. This is appropriate when you're new to the repo, working under time pressure, or making a change whose blast radius is clearly small. Most real situations call for something in the middle, but most engineers' instinct pulls too far toward the first end. This rung is about developing the instinct for the second end, so you can choose deliberately.

### The pre-implementation claim

Before you write a line of code, write this down:

> "The change goes in `[function]` in `[file]`. It is in the `[layer]`. It touches `[collaborators]`. I believe this because `[signals that triangulated it]`. The pattern I'm following is `[existing function or pattern]`. I am not yet understanding `[explicit ignore list]`."

This is not a formality. It is a forcing function that separates "I think I know where this goes" from "I can articulate exactly where this goes and why." If you cannot fill in the blanks, you have not triangulated yet. The claim is also a communication artifact: you can share it with the codebase owner before writing code, and they can correct you cheaply at this stage. Correcting a written claim costs five minutes. Correcting an already-written implementation costs an hour.

The explicit ignore list is the most important part. Naming what you're not understanding forces the hidden assumptions into the open. "I am not yet understanding how the background job queue handles retries" is an assumption you should state before making a change that touches the queue. If it matters, the reviewer will tell you. If it doesn't, you both have confirmed it.

---

## The workflow (copy this)

**Step 1 — Restate the question as a specific behavior change.**
Write one sentence: "When [input or trigger], I need [system] to [behave differently than it does now]." Don't start navigating until you can write this sentence without ambiguity. Vague questions produce vague triangulation. "Improve error handling" is not a question. "When the user submits a form with a duplicate email, return a 422 with an `email_taken` error code instead of a 500" is a question.

**Step 2 — Get a foothold via search.**
Pick the most specific user-visible string or symbol from your question. Search for it with ripgrep. Don't read the results exhaustively — scan for the file that is clearly in the application layer (not a test, not a migration, not a generated file) and that is closest to the behavior you described. That file is your foothold. Note it.

**Step 3 — Trace inward one to three hops and sketch.**
From the foothold, locate the nearest entry point. Trace inward at controlled altitude: step over middleware and framework boilerplate, step into the function that actually handles the behavior. Sketch the path as a short call list (three to six lines, function names only). Mark the layer each hop is in. Stop when you've descended to the function that most directly implements the behavior your question is about.

**Step 4 — Follow the data to the boundary.**
Ask: what data shape is at the center of this change? Find where it's defined (the type, struct, or schema). Scan for every place it's written and every place it's read. Identify the boundary — the seam where the relevant state crosses a layer or a service edge. The insertion point is almost always at a boundary.

**Step 5 — Confirm with a test probe.**
Find the test that covers the function or behavior you've identified. Run it. If you can't run it, at minimum read it to confirm it covers the behavior you care about. Then try breaking the function: rename a key, change a return value, add a throw. Does the test fail? Does the right test fail, with the message you'd expect? If yes, you're in the right place. If no, something is off — the test doesn't cover this path, or there's an indirection layer you missed.

**Step 6 — Check history for owner and shape.**
Run `git log -n 20 --oneline -- [your file]`. Who touched this recently and why? Do those commit messages suggest this file is where this kind of change lands? Run `git blame` on the specific function. Is there a commit that shaped it for a reason related to your change? Read that commit message. This takes two minutes and often surfaces a constraint you would otherwise have learned the hard way.

**Step 7 — Write the insertion-point claim with an explicit ignore list.**
Fill in the template. If you can't fill it in, go back to step 2 with a narrower question. If you can, you're done navigating. Go build.

---

## Produce the artifact

The insertion-point claim. Copy this template, fill it in before writing code.

```
## Insertion-Point Claim

**Change description (one sentence):**
When [trigger/input], [system] should [new behavior] instead of [current behavior].

**Insertion point:**
- File: [path/to/file]
- Function / method: [name]
- Layer: [transport | service/domain | data-access | other: ___]

**Triangulation signals:**
1. Search: found "[search term]" in [file], confirmed I'm in the right module because [reason].
2. Trace: traced from [entry point] → [hop 1] → [hop 2] → [insertion point]; this function is load-bearing because [reason].
3. Data-flow: the [data shape] is defined at [location], crosses a boundary at [seam], change touches it at [point].
4. Test probe: ran [test file / test name], broke [function] by [change made], test [failed as expected | did not fail — see note].
5. History: [git log summary — who touched this, when, why].

**Pattern I'm following:**
[existing function or code pattern this change will match]

**Immediate collaborators this change touches:**
- [collaborator 1]: [how it's affected]
- [collaborator 2]: [how it's affected]

**Blast radius:**
[What could break if I'm wrong. Be specific.]

**Explicit ignore list (things I am not yet understanding):**
- [ ] [system or behavior 1] — irrelevant because [reason]
- [ ] [system or behavior 2] — irrelevant because [reason]
- [ ] [system or behavior 3] — need to revisit before shipping if [condition]

**Corroboration check:**
Do at least two independent signals agree on this insertion point? [Yes / No — explain]
```

---

## Pitfalls

**Pitfall 1: Reading too much before writing the claim.**
The tell: you've been in the repo for three hours, you've opened forty files, and you still haven't written the insertion-point claim. You keep finding one more interesting thing to follow.
Fix: set a timer. At the ninety-minute mark, force yourself to write the claim with whatever you know. The act of writing it reveals the gaps. It is much faster to identify a gap by failing to fill in a blank than by continuing to explore hoping the answer will appear.

**Pitfall 2: The greenfield-rewrite reflex.**
The tell: your first instinct is "this whole layer should be redesigned" or "this function is doing too much, I should split it first." These instincts are often correct and almost always irrelevant to the task at hand.
Fix: before proposing a larger change, write the pattern-fitting change that solves the stated problem. Propose the larger refactor separately. The reviewer can then evaluate the change on its own terms, and you haven't coupled a small behavioral fix to a large structural change whose implications you don't fully understand yet.

**Pitfall 3: False confidence from one signal.**
The tell: you found the string with ripgrep, the file looks right, and you immediately start writing code.
Fix: require corroboration. One signal can be coincidental — a string can appear in a helper, a constant file, a test fixture, or a translation file before it appears in the logic. Before committing to an insertion point, confirm it with a second independent signal. The test probe is the most honest corroborating signal because it can fail.

**Pitfall 4: Skipping the test probe.**
The tell: you've triangulated to a function, it looks right, and you move straight to implementing.
Fix: the test probe is the only signal that actively falsifies your hypothesis. All the other signals are evidence you've interpreted correctly. The probe is a check that your interpretation is mechanically true. It takes five minutes and catches the case where there's an indirection — a feature flag, a dynamic dispatch, an interface — between the function you found and the behavior you care about.

**Pitfall 5: Not naming what you're ignoring.**
The tell: your insertion-point claim has no ignore list, or the ignore list says "N/A."
Fix: every real change in a real codebase sits next to things you didn't explore. If you can't name three things you chose not to understand, you either have a trivial change or you didn't scope deliberately. Write the ignore list before coding. The reviewer will either confirm your ignores are safe or surface the one that isn't — cheaply, before you've built against it.

**Pitfall 6: Choosing the insertion point that's easiest to understand rather than the one that's correct.**
The tell: you put the change in the handler layer because that's where you traced to and it's familiar, but the behavior you're changing is a domain rule that belongs in the service layer.
Fix: once you've identified a candidate insertion point, ask one structural question: "does this change belong at this layer, according to how this codebase defines the layers?" Look at two or three comparable features to see where similar behavior lives. If the codebase consistently puts business rules in a service layer, put yours there, even if it means tracing one more hop.

---

## Terms used

- **Insertion point** — the exact file and function where a planned change belongs, identified before writing code.
- **Triangulation** — locating a target by combining several independent cheap signals (search, trace, data-flow, tests, history) that converge on one small region, rather than exhaustively reading toward it.
- **Corroboration** — confirming a conclusion with a second independent signal before trusting it; one signal can be coincidental, two independently pointing at the same place is meaningful.
- **Scoping** — deliberately bounding how much of a system you read, deciding what to ignore as explicitly as deciding what to study.
- **Mental model** — the working internal picture of a system, built just deep enough to act; not a complete understanding, a sufficient one.
- **Pattern-fitting change** — the smallest change that conforms to the codebase's existing conventions, layering decisions, naming, and error-handling idioms rather than a greenfield ideal.
- **Convention** — an established pattern or style the codebase follows (naming, error handling, how a layer is entered) that new code should match so reviewers recognize it and tests apply the same constraints.
- **Blast radius** — the scope of code and behavior a change can affect; enumerating it before coding is part of the insertion-point claim.
- **Pre-implementation claim** — a written statement, before coding, of where a change goes, why, what it touches, what you're not yet understanding, and whether at least two signals corroborate the location.
- **Probe** — using a test actively (run it, break the code at a specific point, watch it fail) to confirm you've found the right spot rather than just evidence-gathering.
- **User-visible string** — an error message, label, route path, or config key that appears verbatim in code and bridges a symptom description to the logic behind it.
- **Load-bearing call** — the one call in a function that actually carries the behavior you're hunting; what you step into while stepping over everything else.
- **Boundary / seam** — a point where a request crosses from one layer, service, or module to another; where data changes representation; the most common location of an insertion point.
- **Entry point** — a place execution begins: a route handler, a CLI command, a queue subscriber, a scheduled job; the outermost frame you trace inward from.
- **Altitude** — how deep you're reading — skimming for structure at high altitude versus reading a single function line-by-line at low altitude; the expert controls altitude deliberately.
- **Pickaxe** — `git log -S<string>` or `git log -G<regex>`, which finds every commit that added or removed matching code, locating where a behavior was introduced or changed.
- **git blame** — a command attributing each line to the commit that last changed it, used to find the author and the rationale behind specific lines.
- **Churn** — how frequently a file or area changes; high churn signals instability or active development, both relevant when choosing where to insert.
- **Data-flow** — how a value moves and changes through a system: where it's created, how it's transformed, where it crosses a boundary, where it's persisted; complementary to call-graph tracing.
- **Call graph** — a sketch of which functions or modules call which; built by tracing inward from an entry point at controlled altitude.
- **Layer / layering** — the separation of a system into strata (transport/handler, service/domain, data-access); the correct insertion point lives at the layer that owns the kind of change you're making.

---

## Going deeper

**Read:** Go back to rung 8 and run the pickaxe specifically on the region you triangulated to. `git log -S"function_name"` on your insertion point's function name will show you every time it was introduced, moved, or removed — which often surfaces a constraint, a previous attempt at this same change, or a revert with a reason. This is especially valuable if your test probe reveals unexpected behavior.

**Practice:** Take any open-source project above 50k lines that has open "good first issue" or "help wanted" labels. Pick one issue. Set a ninety-minute timer. Fill in the insertion-point claim template before the timer runs out, without writing any code. Do this three times in three different repos. The first time will feel uncomfortable. By the third time, the five-signal sequence will be automatic.

**Practice:** In a repo you know well, deliberately try to fill in an insertion-point claim for a feature you've already shipped. Compare the claim you would have written beforehand with what you actually changed. The gap between them is where your triangulation overshot or undershot — worth studying.

**Bridge to rung 10:** You've now done the hard thing — landed cold and located the insertion point under pressure. The tragedy is that the next engineer to land in this repo will have to do it all over again from scratch, because everything you learned is still inside your head. Rung 10 is about converting that cold landing into durable maps: an architecture overview, module READMEs that describe what a package owns, an ADR for the decision you discovered and might otherwise have fought, an onboarding doc that points at the real entry points and shows how a request flows. The cost of writing those is an hour. The value, paid forward to every engineer who lands here after you, is measured in days. Rung 10 asks: having done this once, what do you leave behind so the next landing is cheaper for everyone?
