# Rung 2 — Read Before You Run — Never Accept Code You Can't Explain

> **If you cannot explain a line to another engineer, you cannot accept it — no matter how confident the model sounded writing it.**

**Tier:** Beginner  ·  **Lesson handle:** A line-by-line reading of a real AI-generated change of at least 30 lines: every nontrivial line annotated with what it does and why, every line you couldn't fully explain on first read flagged, a resolution for each flag (read until understood / verified independently / rejected), and one construct or API you had to go learn before you'd accept it.

---

## Intuition

Imagine you're a notary. Someone slides a stack of documents across the desk and asks you to stamp them. Your stamp means something — it means you attest that you read this, you understand what it obligates the signer to, and you'd testify to its contents under oath. A notary who stamps documents because they're formatted nicely, because the person handing them over seemed trustworthy, or because skimming the first paragraph felt sufficient, is not doing the job of a notary. They're doing the job of a rubber stamp.

Every time you accept a block of AI-generated code into your codebase, you are notarizing it. Your name goes on the commit. Your review, if you're the only reviewer, is the last check before it runs in production. The stamp means "I read this, I understand it, I'd defend it." If you accept code because it compiled, because the tests happened to pass, or because it *looks* like the kind of code that solves this problem — you're rubber-stamping, not reviewing, and the first time anyone actually reads the code with intent is when it's already on fire in production.

This is rung 2 because it's the first HOW after rung 1's WHY, and it's deceptively simple to state: don't accept what you can't explain. Under a deadline, with a model that writes fluent, confident, plausible-looking code in two seconds, this simple rule is astonishingly hard to hold onto. The model's code doesn't look uncertain. It doesn't hedge. It reads exactly like code written by someone who knew what they were doing — because it was trained on code written by people who knew what they were doing. That fluency is precisely what makes it dangerous to skim.

Reading generated code is not the same skill as reading a human colleague's code, and it's for sure not the same skill as writing code yourself. A human colleague's code carries humantells: a sloppy patch under deadline pressure looks sloppy, a rushed fix has rushed-looking edges. Generated code doesn't carry those tells. It carries a different, more dangerous defect signature — the model will invert a boundary condition while keeping the surrounding structure impeccable, call a function argument that has never existed in this codebase, handle four cases with real elegance and quietly drop the fifth, or reach for a plausible-sounding default that is wrong only for the one input that matters. None of these announce themselves. You find them the same way a notary finds the buried clause: by reading every word, tracing what it actually says, not by trusting how professional the document looks.

---

## What's Actually Happening

### The comprehension gate, stated precisely

For every line of code you're about to accept — merge, commit, or hand off as "done" — you must be able to answer three questions to another engineer's satisfaction: what does this line do, why is it here, and what happens if the input is unusual? If you cannot answer all three, you do not accept the line yet. Not "accept it and go back later." Not accepted at all. This is a gate, not a suggestion, and gates that can be silently bypassed under time pressure aren't gates.

Notice this rule says nothing about who wrote the code. It applies exactly as hard to code the model wrote as to code you wrote yourself at 2am and don't fully remember. The test is comprehension right now, not authorship or intent.

There's a temptation to treat this gate as something you satisfy once, retroactively, after the code has already shipped — "I'll go back and understand it if it breaks." That inverts the order the gate is supposed to enforce. The whole value of reading before you run is that it catches the defect before it has a chance to run in front of a user. Understanding code after it has already failed in production is still useful, but it's a different activity entirely — that's debugging, not review, and it costs an incident to obtain the same understanding you could have gotten for free by reading first.

### Comprehension is not confidence

The most common failure at this rung isn't laziness — it's a subtle self-deception. You read a block, it makes intuitive sense, it "feels right" for the problem, and you move on. That feeling is not comprehension. Comprehension means you could redraw the control flow from memory, state what each variable holds at each point, and name the specific condition under which each branch fires. If you can only say "yeah, that looks like it validates the input" — you have a vibe, not an explanation. Vibes are exactly what the model is good at producing and exactly what you must not accept in their place.

### The model's defect signature is different from a human's

Four patterns show up again and again in generated code, and none of them look wrong on a skim:

- **Confident use of things that don't exist.** A method on an object that isn't in this version of the library. A config key that was renamed two releases ago. A helper function the model invented because it's the kind of helper a codebase like this *should* have.
- **Inverted boundaries with perfect surrounding structure.** `<` where it should be `<=`, a check for `null` where the actual failure mode is an empty string, an inclusive range treated as exclusive. The scaffolding around the bug is often the cleanest part of the block.
- **N-1 case handling.** Four cases handled beautifully, the fifth silently falling through to a default, or not handled at all — often because the fifth case wasn't in the prompt and the model optimized for what it was asked rather than what's actually possible.
- **Plausible-but-wrong defaults.** A timeout value, a retry count, a rounding mode, a currency assumption — something that is reasonable-sounding in general and simply incorrect for this system, and that only bites on the input nobody tried in the demo.

```typescript
// AI-generated: reads clean, boundary is inverted silently
function isEligible(age: number): boolean {
  return age < 18; // should be age >= 18 — "eligible" got inverted
}
```

*A one-character boundary error hiding inside otherwise flawless-looking code.*

You don't spot these by looking for bugs. You spot them by reading with intent — tracing what each line actually does to actual values, rather than pattern-matching "this looks like validation" and moving on.

Notice also that none of these four patterns require you to be a stronger engineer than the model to catch. They require you to be a slower one — to actually trace the specific values through the specific branches, on purpose, instead of trusting your first impression of the shape of the code. That's a discipline, not a talent, and it's the discipline this whole rung is built around.

### Explaining the code and verifying the explanation are two different acts

When a block is dense enough that you genuinely can't parse it standalone, it's legitimate to ask the model to explain it. But the model's explanation is generated text too, produced by the same process that may have produced the bug — it is not a ground truth, it's a second draft that can be just as confidently wrong as the first. Asking "explain this" and accepting the answer at face value is not verification, it's outsourcing the gate to the thing the gate exists to check. Read the explanation, then verify it independently: trace the code yourself against the claim, check the referenced API against real docs or real source, or run the specific case the explanation claims is handled. Only once your own trace agrees with the explanation does the explanation count for anything.

### Unfamiliar constructs are a debt, not a shortcut

Generated code will sometimes use a language feature, library idiom, or API you don't personally know — a functional combinator you've never reached for, a framework hook whose lifecycle you haven't internalized, a standard-library function with sharp corners you've never hit. Accepting that code without learning the construct first means you've imported a piece of the system you cannot maintain, cannot debug when it breaks, and cannot reason about the security implications of. This isn't a purity rule — it's practical: six months from now, when this code needs to change and you're the one changing it, "I never actually learned what this does" is not a place you want to be standing. Treat every unfamiliar construct the model reaches for as a small, mandatory side-quest: look it up, understand its actual contract, then decide whether it belongs here.

This is also where the model's plausibility becomes a genuine liability rather than just a convenience. Because it writes unfamiliar constructs with the same fluent confidence it writes familiar ones, there's no signal in the prose to tell you "this part is riskier, look closer." The only way to know which constructs are the ones you actually understand is to check your own knowledge against each one, deliberately, rather than let the model's uniform confidence stand in for your own.

### Volume is the enemy of comprehension

It is trivially easy to ask for, and receive, a 300-line change that you would never have attempted by hand in one sitting. The model will produce it instantly and it will look coherent end to end. But your comprehension budget doesn't scale with the model's output speed — you can read carefully at roughly the same pace you always could. A large accepted diff is either a diff you didn't actually read line by line, or a diff that ate your entire day. Neither is sustainable. The discipline that keeps this rung practical is keeping generated changes small enough that a full line-by-line read is actually feasible in the time you have — and treating "this suggestion is large enough that I'm tempted to skim it" as a signal to break the request into smaller pieces, not a signal to skim faster.

### This rung is the floor everything else stands on

Every later rung — verifying against intent, adversarial testing, security review, design critique — assumes you already did this. You cannot verify that code does what you asked if you never established what it actually does. You cannot adversarially test logic you haven't traced. Skipping this rung under deadline pressure doesn't just risk one bug slipping through; it silently invalidates every review step you think you're doing after it.

---

## The Workflow (copy this)

1. **Before reading, size the change.** If it's more than you can read line-by-line in one sitting, ask for it in smaller pieces before you start. Don't try to speed-read a 300-line block instead.

2. **Read every nontrivial line, in execution order.** Not diff order, not top-to-bottom-of-the-file order if that's not how it runs — the order the program actually executes. Annotate as you go: what does this line do, why is it here.

3. **At each line, ask the unusual-input question.** What happens here if the input is empty, null, huge, negative, or malformed? If you don't know, that's a flag, not a pass.

4. **Flag anything you cannot fully explain on first read.** Don't wave it through because the rest of the block reads cleanly. One unexplained line is enough to hold the whole block.

5. **For each flag, do one of three things — and record which:** read until you genuinely understand it, ask the model to explain and then verify that explanation independently against the actual code or docs, or reject the line and take a different approach.

6. **Look up every unfamiliar construct or API before accepting code that uses it.** Confirm it does what the code assumes it does, in the version you're actually running.

7. **Restate the whole block from memory, out loud or in writing, to a colleague or to yourself.** If you can't restate the control flow and the purpose of each variable without looking back at the code, you don't have comprehension yet — go back to step 2.

8. **Only after every flag is resolved, accept the block.** "Accept" means you'd defend every line of it under questioning, not that it compiled and the demo worked.

9. **Carry forward what you learned.** Any new construct, API, or gotcha you had to learn to clear this gate goes in your own notes — it will show up again.

---

## Produce the Artifact

```
## Comprehension Reading Log

Change under review: ________________________________  (link / commit / diff)
Lines of code: _____   Read in one sitting? [ ] yes  [ ] split into: ______

### Line-by-line annotations (nontrivial lines only)
| Line(s) | What it does | Why it's here | Unusual-input behavior |
|---------|--------------|----------------|--------------------------|
|         |              |                |                          |
|         |              |                |                          |

### Flags — lines I could not fully explain on first read
| Line(s) | What was unclear | Resolution: read-until-understood / verified-independently / rejected | Notes |
|---------|-------------------|----------------------------------------------------------------------|-------|
|         |                   |                                                                        |       |

### Unfamiliar construct(s) I had to go learn
- Construct/API: ________________________________
  What it actually does (confirmed, not assumed): ________________________________
  Source checked (docs / source / repl): ________________________________

### Restate-from-memory check
- [ ] I can restate the control flow of this block without looking at it
- [ ] I can state what each variable holds at each point in the flow
- [ ] I can name the specific condition under which each branch fires

### Verdict
- [ ] Every line accepted has a clear "what/why/unusual-input" answer
- [ ] Every flag was resolved (not just noted and ignored)
- [ ] I would defend every line of this block if questioned
```

---

## Pitfalls

**Pitfall 1: Skimming for "does this look like it solves the problem"**

The tell: you read the block once, it feels like it addresses the ask, and you move on without being able to state what any specific line does to specific values.

Fix: force the three-question gate per line — what, why, unusual-input — before moving to the next line. If you can't answer, you're skimming, not reading.

---

**Pitfall 2: Accepting the model's self-explanation at face value**

The tell: you ask "what does this do?", get an answer that sounds coherent, and stop there without tracing the code yourself.

Fix: treat the explanation as a claim to verify, not a fact. Trace the actual code against it, or run the specific case it claims is handled, before it counts as understood.

---

**Pitfall 3: Accepting an unfamiliar API because "it probably works, the tests pass"**

The tell: you notice a method or function you don't recognize, decide it's probably fine since nothing crashed, and move on without looking it up.

Fix: look it up before accepting the line. Confirm its real contract in the version you're running. Passing tests confirm the paths the tests cover, not that you understand the construct.

---

**Pitfall 4: Requesting and accepting changes too large to actually read**

The tell: you ask for a sweeping change, get 300 coherent-looking lines back, and find yourself tempted to spot-check rather than read every line.

Fix: treat "I'm tempted to skim this" as a hard stop. Break the request into pieces small enough to read completely, and re-request.

---

**Pitfall 5: Letting the fifth case go unchecked because the first four look great**

The tell: the block handles several cases cleanly and confidently, so you assume the coverage is complete without enumerating what cases actually exist.

Fix: before reading the block's handling, independently list every case the input space actually contains. Then check the block against your list, not against how thorough it feels.

---

**Pitfall 6: Treating "I could explain the gist" as passing the gate**

The tell: you can describe roughly what a block is for, but not the specific branch conditions, not what happens on empty or null input, not what each intermediate variable holds.

Fix: use the restate-from-memory step literally — say it out loud or write it down without looking at the code. Vague gist-level understanding fails this test every time it's actually applied.

---

## Terms Used

- **Comprehension gate**: The rule that no line of code is accepted until you can state what it does, why it's here, and what happens on unusual input. A gate, not a best-effort guideline — it either holds or it doesn't.

- **Defect signature**: The characteristic pattern of mistakes a given source of code tends to produce. The model's defect signature (confident nonexistent APIs, inverted boundaries in clean-looking code, N-1 case coverage, plausible-wrong defaults) differs from a human colleague's, which is why reading generated code is a distinct skill.

- **Independent verification**: Confirming a claim — the model's explanation of its own code, in particular — against a source other than the claim itself: tracing the actual code, checking real documentation, or running the case in question.

- **Execution order**: The order lines actually run in when the program executes, as opposed to the order they appear in a file or diff. Reading in execution order is what lets you actually trace what a block does.

- **N-1 case handling**: A defect pattern where a block handles most of the cases in an input space well and silently omits or mishandles the last one — often the case that wasn't explicit in the prompt.

- **Comprehension budget**: The practical limit on how much code a person can genuinely read and understand carefully in a given sitting. It does not scale with how fast the model can produce code, which is why large generated diffs are a structural risk.

- **Rubber-stamping**: Accepting code because it compiles, passes tests, or looks plausible, without the reviewer actually being able to explain what it does. The behavior this rung exists to prevent.

---

## Going Deeper

**Read:** Pull a real AI-generated change of at least 30 lines from your own recent work — one you accepted without a full read at the time. Do the line-by-line reading now, cold, using the workflow above. Compare what you find against what you remember "feeling confident about" when you first accepted it.

**Practice:** Next time a model hands you a block using a construct or API you don't recognize, stop before you even judge whether the code is correct. Go look up the construct's real contract first. Notice how often your read of the surrounding code changes once you actually know what that one piece does.

**Practice:** Time yourself doing a genuine line-by-line read of a 30-line block, annotating as you go. Use that number as your honest comprehension rate. Next time you're tempted to accept a much larger change in the same sitting, do the math on how long a real read would take — and decide whether you actually have that time, or whether you're about to skip the gate without admitting it.

**Bridge to Rung 3:** Reading tells you what the code says — line by line, you now know exactly what it does. It does not yet tell you whether that's what you actually wanted, or whether it does anything extra you didn't ask for. Rung 3, "Verify Against Intent — Does It Do What You Asked, and Only That," picks up from here and requires you to stop reading and start running: exercising the code adversarially against the stated intent, not just tracing it on the page.
