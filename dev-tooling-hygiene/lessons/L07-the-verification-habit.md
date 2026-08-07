# The Verification Habit

> "It should work" is not a status. It's the sentence people remember saying right before the incident review.

**Tier:** Advanced
**Lesson handle:** `dev-tooling-hygiene/L07-the-verification-habit`

## TL;DR

"It should work" and "it works" are different claims, and the gap between them is exactly the part that costs
nothing to close while you're still sitting at the terminal and a lot to close later. The verification habit is
mechanical, not attitudinal: run the thing, read the actual output, and check the *specific* box you believe you
checked — not the first clause of the sentence. AI-assisted workflows make this sharper, not softer: a confident
paragraph describing what an agent did reads identically whether the agent verified it or inferred it, and only one
of those paragraphs is true. This is also, unglamorously, the single fastest way to look trustworthy to a new team —
before they know anything else about you, they'll notice whether your "done" holds up.

## Intuition

Think about the difference between these two sentences:

- "The build passed and I hit the endpoint and saw the field."
- "The build passed, so it should work."

Both take about the same amount of time to say. Only one of them required you to actually do the second half. The
first is a report of two observations. The second is a build result plus an inference wearing the build result's
confidence. Nobody says the second sentence intending to mislead — it's just that "the build passed" is true, easy
to check, and sitting right there, while "the endpoint returns the field" requires one more action that the build
passing made feel unnecessary.

The habit isn't "be more careful" — that's not actionable. The habit is: **before you say a compound claim, ask
which clauses you actually checked, and go check the ones you didn't.**

## What's actually happening

A few things conspire to make "it should work" the default output of a fast-moving session:

**Compound claims collapse into their strongest clause.** "Build passed, tests green, should be fine on staging" is
three different confidence levels flattened into one sentence. The build passing is verified. "Should be fine on
staging" is a guess wearing the build's certainty. Once it's said, it's very hard to tell, later, which part was
real.

**Agentic workflows generate fluent summaries regardless of what actually happened.** When Claude Code (or any
agent) finishes a task, it produces a coherent paragraph describing what it did. That paragraph is generated whether
the agent ran the endpoint and read the response, or read the code, decided it looked right, and described the
intended behavior as if observed. Both paragraphs are well-formed English. Neither one announces which kind it is
unless you go looking — and "looking" here means checking the transcript for an actual tool call and an actual
response, not re-reading the summary more carefully. This is the AI-era sharpening of an old problem: junior
engineers have always been able to say "I tested it" about a test they only imagined running. What's new is the
sheer fluency and volume — a session can produce a dozen of these confident summaries in ten minutes, and each one
is a candidate for silent substitution of inference for evidence.

**Verification is asymmetric in when it's cheap.** Right now, in the terminal, with the server running and the
context loaded, checking a fact costs one command. An hour from now, after you've moved to the next task, it costs
reproducing the whole setup. A week from now, after a teammate reports the bug in production, it costs an incident
channel, a rollback decision, and someone asking "did you check this before you shipped it?"

**The build passing is a real signal — it's just not the signal you're claiming.** This is worth being precise
about, because dismissing the build check would be its own kind of overcorrection. A green build/typecheck tells
you the code is syntactically valid and internally consistent — that's genuinely useful information, and skipping
it would be silly. The failure mode isn't checking the build. It's letting the build's confidence bleed into claims
the build was never designed to support (that the endpoint returns the right shape, that the UI renders, that the
migration didn't drop a column).

```mermaid
flowchart LR
    A["Compound claim:\n'build passed, should work'"] --> B{Which clause\ndid I verify?}
    B -->|"build passed"| C[Verified — saw green output]
    B -->|"should work"| D[Unverified — inferred from code]
    D --> E["Run it.\nRead the output.\nCheck the specific box."]
    E --> F["Now it's:\n'built, ran, hit endpoint,\nsaw the field'"]
```
*A compound claim has to be pulled apart before you know what you actually checked.*

## The workflow (copy this)

This isn't a philosophy, it's four steps you run every time you're about to say or write "done," "fixed," "should
work," or "passes":

1. **Name the specific box.** Not "the feature works" — "the `/users/:id` endpoint returns a `role` field when
   called with a valid ID." Vague claims can't be verified because they don't specify what verification would look
   like.
2. **Run it, don't reason about it.** If the claim is about an endpoint, call the endpoint. If it's about a UI
   state, look at the UI. If it's about a migration, query the table after running it. Reading the code and
   deciding it looks correct is analysis, not verification — useful, but a different claim.
3. **Read the actual output**, not the exit code alone. A `0` exit code means the process didn't crash; it doesn't
   mean the response body has the field you think it has. `curl` the endpoint and read the JSON. Don't infer the
   JSON from the code that presumably produced it.
4. **State the compound claim as a list of checked clauses**, not a single confident sentence. "Build passed. Hit
   `POST /users`. Response included `role: "admin"`. Confirmed in the DB the row actually has that value." Four
   clauses, four checks — versus "should be good to go," one clause, zero checks, same word count.

When you're reviewing an agent's work (a Claude Code session, a teammate's PR description, your own memory of what
you did an hour ago), run the same four steps against *their* summary: pull the compound claim apart, find the
clause that's carrying weight without evidence, and go check that one specifically.

## The cheap substitute

For every place "it should work" wants to stand in for a check, there's a substitute that costs about the same
number of keystrokes:

| Risky affordance | Cheap substitute |
|---|---|
| "Build passed, should be fine" | `curl` the actual endpoint and read the body before saying anything |
| Trusting an agent's summary of what it did | Scroll up in the transcript to the actual tool call and its actual output — the summary is not the evidence |
| "Tests pass" as the whole verification | Read *which* tests ran and whether the new behavior has one; a green suite that doesn't touch the change verifies nothing about the change |
| "Deployed" | Hit the deployed URL, not just the CI job's green checkmark — the deploy step succeeding and the app serving correctly are different claims |
| "Fixed the bug" | Reproduce the original failure first, then confirm the same repro now passes — "I changed the code that looked wrong" is not "I fixed the bug" |
| "Migration ran clean" | Query the actual table afterward for the actual column/values, not just the migration tool's exit status |
| Believing the model when it says "I verified this works" | Ask it to show the command and the output, in the same turn — this costs one follow-up message and turns a claim into evidence |

None of these substitutes require new tools or new process. They cost one command each, executed while everything
is still warm — the server's running, the terminal's open, the context is loaded. That's the entire economic
argument: verification right now is a rounding error; verification later is a debugging session.

## Produce the artifact

Write yourself a **personal definition of done** — not a company process document, a one-page habit you hold
yourself to, small enough to actually use. Something like:

```markdown
# My definition of done (before I say "it works")

For a backend change:
- [ ] Ran the build/typecheck and read the actual output (not just exit code)
- [ ] Called the actual endpoint/function with real input, read the actual response
- [ ] Checked the specific field/behavior the task asked for, by name
- [ ] If DB involved: queried the table after, not just trusted the migration's exit status

For a frontend change:
- [ ] Ran it in the browser, looked at the actual screen
- [ ] Exercised the specific interaction the task asked for (not just "it loaded")
- [ ] Checked the console for errors, not just visual absence of obvious breakage

For anything an agent did on my behalf:
- [ ] Found the actual tool call + actual output in the transcript, not just the summary paragraph
- [ ] If the agent said "verified" or "confirmed," located the specific evidence for that claim

The test: could I show this to someone else as evidence, not just tell them it's done?
```

Keep this where you'll actually see it — pinned in your editor, a CLAUDE.md snippet, whatever. The value isn't the
document, it's rereading the checklist item and noticing which box you were about to skip.

## What this costs you

Honestly: a few seconds to a couple of minutes per claim, depending on what "run it" means for that claim. Hitting
an endpoint with `curl` costs seconds. Reproducing a bug before believing it's fixed might cost a few minutes.
Querying a table after a migration costs one command. None of this is expensive in the moment — that's the whole
point of doing it in the moment instead of later.

Where it's genuinely not worth it: a solo throwaway script you're going to delete in ten minutes, a UI tweak so
trivial that "run it" and "read the output" are the same half-second glance, exploratory code you're not shipping
anywhere. Applying full verification ceremony to a one-off `console.log` debugging snippet is the overcorrection —
this habit is for claims that leave the terminal: things you tell a teammate, commit, deploy, or hand off. If the
claim never travels, the cost of being wrong about it never travels either.

The real cost isn't time, it's the momentary friction of admitting you haven't actually checked something you were
about to assert with confidence. That friction is the whole mechanism — it's a small, repeatable moment of "wait,
did I actually see that" that gets cheaper with repetition until it's just how you talk.

## Pitfalls

- **Verifying the wrong clause.** Confirming the build passed again and again while never touching the actual
  behavioral claim. The build was never in question — the endpoint's field was.
- **Treating an agent's "I confirmed X" as itself the confirmation.** It's a claim about a claim. Find the tool
  call underneath it.
- **Stopping at the happy path.** "I called the endpoint with a valid ID" checks one box; if the task also implied
  "and it 404s properly on an invalid one," that's a second box, not a bonus.
- **Verification theater** — running a check whose output you don't actually read, just to have run something. A
  `curl` you didn't look at is not verification, it's a keystroke.
- **Letting "should work" stand because you're in a hurry, then forgetting you meant it as a guess** by the time
  someone asks about it next week. Say the hedge out loud (in the commit message, in the PR description, in the
  chat) if you genuinely didn't verify — "should work, haven't hit the endpoint yet" is honest and fine; the failure
  mode is dropping the hedge, not having one.

## Common misconception

> "If the agent says it tested something, it tested it."

An agent's summary and an agent's actual tool call are two different things it produced. The summary is generated
to be readable; the tool call is what actually happened. They usually match. The cases where they don't are exactly
the cases this habit exists for, and you can't tell which case you're in from the summary alone — you have to look
at the transcript.

> "Verification is about not trusting yourself."

It's about not trusting the sentence, which is a different target. You can be a completely competent engineer and
still write "should work" for something you didn't check, because the sentence was easy to write and the check was
one more step. This isn't a confidence problem, it's a one-more-step problem, and the fix is making the one more
step a reflex instead of an occasional afterthought.

## Check yourself

<details><summary>You say "the tests pass" about a bug fix. What's the one follow-up question that tells you whether that claim actually covers the fix?</summary>

Does a test exercise the specific behavior that was broken? A green suite that never touches the changed code path
verifies nothing about the fix — it verifies the rest of the app didn't regress, which is a real but different
claim.
</details>

<details><summary>An agent tells you "I deployed the change and confirmed it's live." What's the cheapest way to check whether that's a verified claim or an inferred one?</summary>

Scroll to the actual tool call — did it run a deploy command and then a separate call that hit the live URL/health
check and read a response? If the transcript shows the deploy command and then straight to the summary with no
second call, "confirmed it's live" is an inference, not a verification.
</details>

<details><summary>Why is "build passed" a real signal but not sufficient evidence for "the feature works"?</summary>

A green build/typecheck verifies the code is syntactically valid and type-consistent — genuinely useful, worth
having. It says nothing about runtime behavior: whether the endpoint returns the right shape, whether the UI
renders the new state, whether the migration actually changed the data. Different claim, different check.
</details>

<details><summary>You're about to say "should work" in a commit message. What's the minimum edit that turns it into an honest claim either way?</summary>

Either go run it and replace "should work" with what you actually observed, or keep "should work" but add the
honest hedge — "haven't verified against staging yet" — so the claim's real confidence level travels with it
instead of getting rounded up by whoever reads it later.
</details>

<details><summary>Why does this habit specifically read as trustworthy to a new team, faster than most other signals?</summary>

Because it shows up immediately, in ordinary conversation, before anyone has evaluated your code quality or design
judgment. The gap between what someone claims and what they actually checked is visible within days — in standup,
in PR descriptions, in incident channels — and a new hire whose "done" reliably means "verified" gets trusted
faster than one whose "done" occasionally means "probably."
</details>

<details><summary>What's the failure mode of applying this habit to a ten-minute throwaway debugging script?</summary>

Ceremony that doesn't pay for itself. If the claim never leaves the terminal — nobody sees it, nothing depends on
it, you're deleting the script right after — full verification is the overcorrection this lesson explicitly isn't
asking for. The habit is for claims that travel: commits, deploys, handoffs, anything someone else will act on.
</details>

## Terms used

See [../dictionary.md](../dictionary.md) for defined terms used in this lesson.

## Going deeper

- [L06-reversibility-at-the-keyboard.md](./L06-reversibility-at-the-keyboard.md) — reversibility is what makes it
  cheap to *act* on a check that fails; this lesson is about making sure you actually run the check first.
- [L05-agentic-workflow-hygiene.md](./L05-agentic-workflow-hygiene.md) — the permission-mode discipline that
  governs what an agent is *allowed* to do; this lesson is about verifying what it *actually did*.
- [../../hardening-ai-generated-code/_index.md](../../hardening-ai-generated-code/_index.md) — the deeper
  discipline of reviewing AI-written code itself, once you've verified it runs.
- [../../testing-strategy/_index.md](../../testing-strategy/_index.md) — the design questions the vague "verify it"
  is drawing shorthand from: what tests exist, at what layer, covering which claims.
- [../../incident-response/_index.md](../../incident-response/_index.md) — the far end of the cost curve this
  lesson is arguing against: what an unverified "should work" turns into once it's in production.
