# The 80/20 of Confident Bugs

> AI writes the working-looking 80% in minutes and confidently invents the dangerous 20% — and that 20% is exactly what touches your data.

**Tier:** Beginner · **Lesson handle:** A written one-sentence "reviewer's contract" you could say aloud to a non-technical operations leader, plus a marked-up copy of an AI-generated integration snippet with at least three danger zones annotated.

---

## Intuition

Imagine you hire the fastest junior developer you have ever seen. She can scaffold a complete CRM webhook handler in four minutes. She never pauses, never furrows her brow, never says "hmm, I'm not sure how their API handles duplicate events." She just types. The code compiles. The demo works. She hands it to you with a confident smile and zero caveats.

That junior is every AI code tool you will use this year — Lovable, Base44, Claude Code, Cursor, Copilot, Codex. They are extraordinarily fast at the part of software that is pattern-matching: "given a webhook payload, parse the fields, call the downstream API, return 200." That is the 80%. It looks correct because the shape is familiar. REST calls look like REST calls. The function names are sensible. The happy path runs clean.

The problem is the remaining 20%: the edges, the failure modes, the security assumptions baked invisibly into the generated code. What happens when the downstream API returns a 429? What happens when the payload arrives twice? What happens when the participant ID in the payload does not match any row in your database — does the code create a phantom record, skip silently, or throw an unhandled exception that kills the process? The model does not flag these gaps. It fills them with plausible-sounding inventions, because that is what next-token prediction does. It cannot distinguish "I know the answer" from "I am about to make something up that sounds right."

The dangerous part is not that AI gets things wrong. It is that it gets the easy things right and the hard things wrong with identical confidence. You have no signal. The code that will silently double-charge a research participant's incentive payment looks exactly as authoritative as the code that correctly parses the webhook signature.

---

## What's actually happening

**The shape of the 80% is familiar; the shape of the 20% is context-specific.** Language models are trained on enormous volumes of code. They have seen thousands of webhook handlers, OAuth flows, and database upserts. So when you ask for "a webhook handler that syncs a new panel member from our CRM to our incentives platform," the model has strong priors on the pattern. It will generate something that resembles the real thing closely enough to pass a quick read and a demo against test data.

But the 20% — the questions the model has to answer to complete the code — is specific to your integration, your vendor's quirks, your data contract, your failure policy. Has this vendor's webhook ever sent a `null` for `participant_email`? Does their API de-duplicate by idempotency key or by your client-assigned ID? What is the retry behavior if you return a non-200 before you finish writing to the database? The model does not know. Rather than leave a `TODO` or raise an error, it picks the most statistically common answer from its training distribution and writes it in as if it were deliberate design.

This is the mechanism: **confident gap-filling**. The model is not lying. It genuinely has no meta-awareness that it is guessing. It has no internal register that says "I am about to invent a behavior that may not match what this vendor actually does." Every line it produces feels, from its perspective, like completing a familiar pattern.

**Why this matters more in a research-panel context than in most engineering environments.** Most software bugs produce visible errors — a crashed server, a failed test, a 500 in the logs. The AI-generated glue code connecting Interpret's CRM hub to its satellite platforms (incentives, behavior/profile, survey, video-rescreening) is more dangerous because the most likely failure mode is a *silent* one. A sync job that swallows errors and returns 200 anyway. A participant record that gets partially updated. A payment that fires twice because the idempotency logic was invented rather than verified against the actual payment vendor's contract. Nobody sees this in the dashboard. The research team gets subtly wrong data. The panel's integrity erodes quietly.

**The reviewer owns every line.** This is the principle that the rest of this guide builds on. When a senior engineer merges AI-generated code, she is not reviewing "what the AI did." She is reviewing code she is about to claim authorship of. The legal, ethical, and operational accountability does not transfer to the tool. If that webhook handler double-pays participants, the explanation "the AI wrote it" is not a defense — not to the operations leader whose vendor relationship just got poisoned, not to the finance team reconciling incentive payouts, not to the IRB if biometric data got touched incorrectly.

This is uncomfortable but clarifying. If you would not merge a junior's PR without reading every line, you do not merge an AI's output without reading every line. The speed gain comes from the first 80%. You still owe the 20%.

**Compiles and demos is not the same as safe to run against real participant data.** There is a useful mental checkpoint to internalize before any AI-generated code graduates from a sandbox to production data: "Has this code been tested against the actual failure paths, or only the happy path?" A demo with fabricated test records in a staging environment proves that the model correctly understood the shape of the task. It proves nothing about what happens when a real GEG panel member's record arrives malformed, when the downstream API is rate-limited at 3 a.m., or when a webhook fires twice within 200 milliseconds because the sending system retried.

The distinction between "compiles and demos" and "safe for production PII" is not a matter of more testing. It is a matter of deliberately hunting for the 20% the AI confidently skipped: the error paths, the edge conditions, the security assumptions (authentication bypass, missing authorization checks, hardcoded credentials the model pasted in because that is what the examples in its training data looked like). That hunt is the work this guide teaches.

---

## The workflow (copy this)

Use this checklist every time you receive AI-generated integration code before it touches production data.

**Step 1 — Read for shape, not correctness.**
First pass: do not try to verify every line. Ask only "does this roughly do what I asked?" If the shape is wrong (wrong endpoints, wrong data model), send it back. If the shape is right, move to step 2.

**Step 2 — Identify every seam.**
A seam is any place the code reaches outside itself: an HTTP call, a database read or write, a filesystem operation, a queue publish, a secret being read. List them. These are the only places a bug can cross into your data or your vendor relationships.

**Step 3 — Audit each seam for the 20%.**
For each seam, ask four questions:
- What happens when this call fails (network error, 4xx, 5xx, timeout)?
- What happens when this call is made twice with the same input?
- What assumptions does this code make about the shape of the response, and are they documented in the actual vendor API spec?
- What credentials or permissions does this call require, and does the code handle the case where those are missing or expired?

If the code has no answer to any of these — if it swallows the error, if it has no idempotency handling, if it assumes a field is always present — you have found the 20%.

**Step 4 — Write the one-sentence contract.**
Before you merge, write one sentence (aloud or on paper) that you could say to the operations leader who owns these integrations: "This code does X, handles Y failure cases, and will never silently corrupt Z." If you cannot finish the sentence, you are not done.

**Step 5 — Mark the danger zones.**
Annotate the code (in comments or in your review notes) with at least three specific places you found the 20% and what you did about each. This is your artifact for this lesson.

---

## Produce the artifact

Take a piece of AI-generated integration code — ideally from your own recent work, or generate a representative example (a webhook handler that syncs a panel member from a CRM to an incentives/payments platform). It should be 30–80 lines.

Read it using the workflow above. Produce:

1. **A marked-up version of the code** with inline comments at every danger zone you found. Each comment should name the failure mode and say what the correct behavior should be. Aim for at least three annotations.

2. **Your reviewer's contract sentence** — one sentence, in plain English, that you could say to a non-technical operations leader who owns vendor relationships and PII. It must be specific enough that she could hold you accountable to it. Example shape (do not copy verbatim): "This handler verifies the webhook signature before touching any data, rejects duplicate events using [mechanism], and logs a structured error with the participant ID if the downstream call fails — it will never silently drop or double-write a record."

The combination of annotated code plus the contract sentence is your deliverable. If you cannot write the contract sentence, that is diagnostic — return to the code and keep hunting.

---

## Pitfalls

**Pitfall 1: Reading for familiarity instead of reading for gaps.**
The most common review failure is pattern-matching the code's shape ("yes, this is a webhook handler") and mistaking that for correctness. Familiarity is not verification. Force yourself to ask "what happens when this goes wrong" at every seam — not "does this look right."

**Pitfall 2: Trusting the demo.**
A successful demo against test data is evidence the happy path works. It is not evidence about failure paths, because demos almost never exercise them. A demo against fabricated participant records in a staging environment says nothing about what happens when a real participant record arrives with an unexpected null field.

**Pitfall 3: Assuming the AI used the right API version.**
AI models have training cutoffs. The vendor API the model was trained on may have changed. Always cross-reference generated API calls against the vendor's current documentation, especially for authentication schemes and error response shapes. This is especially true for payment and identity APIs, which rotate breaking changes more often than most.

**Pitfall 4: Treating the contract sentence as a formality.**
The one-sentence contract is not documentation theater. It is a forcing function. If you cannot say it confidently and specifically, you have not finished the review. The sentence will feel uncomfortable to write if the 20% is still there — which is the point.

**Pitfall 5: Conflating "the AI is wrong" with "the AI is unreliable."**
The goal of this guide is not AI skepticism. AI-generated code is genuinely useful — it dramatically accelerates the 80% and often gets non-trivial logic right on the first try. The goal is calibrated trust: fast acceptance on the pattern-heavy parts, deliberate scrutiny on the edge cases and security assumptions. Blanket skepticism wastes the speed benefit. Blanket trust is how silent data corruption happens.

---

## Terms used

**Seam** — any point where code crosses a boundary to an external system: an HTTP call, a database write, a queue publish, a secret read. Bugs that damage data almost always cross a seam.

**Confident gap-filling** — the mechanism by which a language model completes code it does not have specific knowledge about, by selecting the most statistically common answer from its training distribution, without signaling that it is guessing.

**Happy path** — the execution flow where every input is well-formed, every API call succeeds, and no edge case applies. AI-generated code is typically correct on the happy path and unverified on all others.

**Silent failure** — a bug that consumes an error condition without surfacing it: swallowing an exception, returning 200 when a write failed, skipping a record without logging. In an integration context, silent failures are the most dangerous category because they degrade data quality without triggering alerts.

**Idempotency** — the property of an operation that can be applied multiple times without changing the result beyond the first application. A webhook handler that is not idempotent will produce incorrect data if the sending system retries delivery (which all well-behaved systems do).

**Reviewer's contract** — the one-sentence commitment a reviewer makes about what the code does, what failures it handles, and what it will never silently do. It functions as a forcing function: if you cannot write it, you have not finished the review.

**The 20%** — shorthand in this guide for the edges, failure paths, security assumptions, and vendor-specific behaviors that AI-generated code fills with confident inventions rather than verified facts. Not literally 20% of lines — a figure of speech for the gap between "compiles and demos" and "safe for production PII."

---

## Going deeper

The next lesson, L02 (The Confident-Bug Taxonomy), gives the 20% a precise shape: nine named failure modes you can hunt for systematically. Once you have names for the categories, auditing a seam becomes faster because you know what questions to ask.

For the broader engineering literature on where AI code generation fails, the 2023 academic work on "hallucination in code synthesis" and empirical studies on Copilot-generated security vulnerabilities (Pearce et al., "Asleep at the Keyboard") are the most cited starting points. The core finding across multiple studies is consistent with the model here: AI tools produce syntactically correct, functionally plausible code at high rates, while introducing security-relevant errors — missing authentication checks, incorrect cryptographic usage, unsafe deserialization — at rates that are not obvious from reading the output.

For the operations context specifically: the scariest failure at Interpret is not a server going down. It is an integration that appears to be working, passes casual inspection, and is quietly corrupting the panel data that the entire GEG moat depends on. The discipline this lesson introduces — reading for gaps, not for familiarity; writing the contract sentence before merging — is the first and most important habit in preventing that class of failure.
