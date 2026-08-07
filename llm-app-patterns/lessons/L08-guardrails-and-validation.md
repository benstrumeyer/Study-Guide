# Guardrails & Output Validation
> Wrap the call in input and output validation; never let raw model output drive a side effect without a gate.

**Tier:** 8/10 - Advanced | **Lesson handle:** `guardrails-and-validation`

## Intuition

You already know how to get *typed* output from a model — Lesson 3 covered schema-conformant JSON, repair loops, validate-then-trust. This lesson is about a different question: even when the JSON parses cleanly and matches your schema, should you let it fire the refund, delete the row, send the email, or execute the SQL?

Schema validity and *safety* are not the same property. A model can hand you a perfectly-typed object — `{"action": "refund", "amount": 50000, "currency": "USD"}` — that is syntactically flawless and semantically catastrophic. The type checker is happy. Your bank account is not.

Think of your LLM call the way you'd think of a form submission from an anonymous user on the public internet. You would never take `req.body` and pass it straight to `db.execute()`. You'd validate it, sanitize it, check it against business rules, maybe rate-limit it, maybe queue it for a human to glance at if the stakes are high enough. A guardrail is the same discipline applied to a different untrusted input source — one that happens to write fluent English and can be *argued into* saying almost anything.

The mental model for this whole lesson: **the model output is user input you didn't get to choose the format of.** It came from a black box that was itself fed some fraction of your *actual* untrusted user input (the prompt), laundered through billions of parameters, and handed back to you dressed as structured data. Trusting it by default is the mistake. Gating it is the job.

## What's actually happening

There are two separate places guardrails belong, and conflating them is the single most common design error in this space.

**Input guardrails** run before the model call. They inspect what's about to go *into* the prompt — user text, retrieved documents, tool outputs from a previous loop iteration — and look for things that shouldn't be there: prompt injection attempts, PII that shouldn't be forwarded to a third-party API, requests that are out of scope for this feature entirely, content that trips a policy filter. Input guardrails protect the *model call itself* and everything downstream of it — they're your first line against injected instructions hijacking the agent loop (Lesson 6) or a tool-calling loop (Lesson 5) into doing something the user never asked for.

**Output guardrails** run after the model responds, before anything the response says gets *acted on*. They check: does this conform to the schema (structural), does it violate a business rule (semantic — a refund amount over the account balance, a SQL query with a `DROP TABLE`, a date in the past for a future appointment), does it contain content that shouldn't reach the user (a leaked system prompt fragment, an unsafe recommendation, a hallucinated fact stated as certain when the retrieval context didn't support it), and — the sharpest test — is this the kind of side effect that deserves a human check before it fires at all?

The key structural insight is this: **a guardrail is not a bigger try/catch.** It's a policy decision with three possible outcomes, not two. Most engineers build a binary gate — pass or reject — and stop there. Production systems need a third path: *escalate*. Some outputs are clean, some are clearly bad and should be rejected outright, and a meaningful middle band is neither — it's plausible but consequential enough that a human should glance at it before it executes. A guardrail that only knows pass/fail either lets too much through (if the reject bar is set loose to avoid annoying users) or blocks too much (if it's set tight and now legitimate requests bounce). The escalate path is what makes guardrails viable in the messy middle where most real traffic lives.

This connects directly to Lesson 7 (fallbacks, retries, timeouts): a validation failure is not the same failure mode as a timeout. Retrying a timed-out call with the same prompt might just work. Retrying a call that produced a *policy-violating* output with the identical prompt will almost certainly produce the same violation — you're not looking at noise, you're looking at a systematic response to the input. The correct move for a validation failure is usually **repair** (re-prompt with the specific violation named, as in Lesson 3) or **reject with a specific reason**, not blind retry.

And it connects to Lesson 9 (cost and latency budgets): every guardrail — a regex, a second model call acting as a judge, a rules engine, a human queue — costs something. A judge-model guardrail roughly doubles your latency and cost for that call. The discipline is matching guardrail *weight* to the actual risk of the action downstream, not applying the heaviest available check to everything uniformly.

> **Common misconception:** "I validated the output against my JSON schema, so it's safe to act on." Schema validation confirms *shape*. It says nothing about *correctness* or *safety*. A schema-valid tool call to `transfer_funds(to="attacker_account", amount=999999)` is still schema-valid. Structural validation and semantic/policy validation are different checks and you need both — one for "is this the right shape," a second for "is this the right thing to do."

## The workflow (copy this)

```mermaid
flowchart TD
    A[User input] --> B{Input guardrail}
    B -->|blocked| B1[Reject: log + user-facing refusal]
    B -->|clean| C[LLM call]
    C --> D{Output: schema valid?}
    D -->|no| E[Repair loop<br/>Lesson 3]
    E -->|exhausted retries| B1
    D -->|yes| F{Policy / business-rule check}
    F -->|clear violation| B1
    F -->|clean| G{Risk tier of the action}
    F -->|ambiguous or high-stakes| H[Escalate: human review queue]
    G -->|low risk| I[Execute side effect]
    G -->|high risk| H
    H -->|approved| I
    H -->|denied| B1
    I --> J[Log input, output, gate decision, actor]
```
**Caption: every side effect passes through structural validation, then policy validation, then a risk-tiered decision — pass, reject, or escalate to a human — and every path is logged.**

Concretely, building this for a given feature:

1. **Classify the side effect's blast radius before you write any validation code.** Is this action reversible (draft an email a human still has to click send on) or irreversible (send the email, charge the card, delete the record)? Is the cost of a false positive (blocking something legitimate) worse or better than a false negative (letting something bad through)? This classification decides how much guardrail weight the action deserves — you are setting a policy, not writing a filter.

2. **Write the input guardrail as a narrow, explicit allowlist of what's in scope**, not a blocklist of what's forbidden. Blocklists lose the arms race against creative phrasing and prompt injection every time; a scope check ("this assistant only answers questions about order status") is far harder to argue around than a list of banned words. Where you must check for injection or unsafe content specifically, treat that as a separate concern (cross-link: ai-safety-and-guardrails covers the injection-detection techniques themselves in depth — this lesson is about *where in your pipeline* the check sits and what happens to its verdict).

3. **Validate structure first, cheaply, before anything else.** Schema/type validation (Lesson 3's territory) is fast and deterministic — run it before any semantic check, since there's no point evaluating business rules against malformed data.

4. **Validate semantics second, against your actual business rules**, not generic content-safety heuristics. "Is the refund amount ≤ the order total" is a rule specific to your domain that a generic safety classifier will never know to check. This is usually plain code — comparisons, lookups, range checks — not another model call. Cheap, deterministic checks should always run before expensive ones.

5. **Only reach for a model-as-judge check when a rule can't be written.** "Is this response condescending" or "does this recommendation match what a licensed advisor would say" resist hard-coded rules. A second, often smaller/cheaper model call scoring the first model's output against a rubric is legitimate here — but know you've now doubled cost and latency for that step, and that the judge itself can be wrong. Reserve it for the cases rules genuinely can't cover.

6. **Define the risk tiers and what each does with an escalation, in advance, as a table your team agrees on** — not as an ad hoc `if amount > 100` sprinkled in code. See the table below.

7. **Make rejection and escalation first-class states with their own logging and their own user-facing behavior**, not just an exception that bubbles up. A user who gets a silent failure when their legitimate request got blocked will never trust the feature again; a rejection needs a reason (or a safe, non-revealing paraphrase of one) and, where possible, a path to a human.

8. **Log the full gate decision, not just the outcome:** what was checked, what the input and output were, which rule fired, and who or what approved an escalation. This log is what Lesson 10's observability layer consumes, and it's what lets you audit "why did the system let *that* through" six months later.

## Produce the artifact

For a feature you're shipping — pick something concrete, e.g. "an LLM-drafted refund approval" or "an agent that can update a customer's shipping address" — write a one-page **guardrail policy** with these sections. This is the artifact a security reviewer or a skeptical teammate should be able to read in five minutes and know exactly what's gated and what isn't.

```markdown
# Guardrail Policy: <feature name>

## Side effect(s) this feature can trigger
- <effect 1>: reversible? irreversible? blast radius if wrong?
- <effect 2>: ...

## Input guardrail
- Scope (allowlist): what this assistant is permitted to act on
- Injection/PII handling: <link to ai-safety-and-guardrails technique used>
- On block: <user-facing behavior, log fields>

## Output guardrail — structural
- Schema: <link to schema definition>
- On invalid: repair attempts = N, then <reject/escalate>

## Output guardrail — semantic
- Rule 1: <business rule, deterministic check>
- Rule 2: ...
- Judge-model check (if any): <what it scores, why a rule couldn't>

## Risk tiers
| Tier | Condition | Action |
|---|---|---|
| Low | ... | auto-execute |
| Medium | ... | escalate to queue |
| High | ... | escalate + require secondary approval |

## Logging
- Fields captured on every decision: <list>
- Where the log lives, who reviews it, how often
```

Fill it in for real. If you can't fill in the "Risk tiers" table with concrete conditions, that's a signal the feature isn't ready to ship — you're about to gate on vibes.

## Pitfalls

- **Trusting a schema-valid tool call because it's schema-valid.** Covered above — repeat it until it's automatic. Structural validity is necessary, never sufficient.
- **Using the same model to generate and judge its own output with no independence.** A model that produced a bad answer because it was confidently wrong will often confidently approve that same answer when asked to check it, especially if the judge prompt is just "is this correct?" with no external ground truth to check against. Judge checks are only as good as what they're grounded against — ideally a rule, a lookup, or retrieved evidence, not just the model's own re-read of its own words.
- **Blocklisting instead of allowlisting for input guardrails.** You cannot enumerate every way a user (or an attacker) can phrase a request. You *can* enumerate what your feature is actually for. Scope checks age far better than banned-word lists.
- **Building one guardrail weight for every action.** Running an expensive judge-model check on a read-only "look up my order status" call wastes latency and money for zero risk reduction; skipping any check at all on "delete this customer's account" is negligent. Risk-tier the checks, not just the actions.
- **No escalation path — only pass/fail.** Forces you to choose between annoying users with false-positive rejections or accepting false-negative risk. The escalate lane is what lets you set the automatic-reject bar conservatively tight (protect the business) while still serving the ambiguous middle (serve the user) via a human.
- **Validating once at the top of a multi-step agent loop and assuming it holds.** In an agent loop (Lesson 6) or a tool-calling loop (Lesson 5), each *step's* output needs its own gate before its side effect fires — a plan that looked safe at step 1 can produce an unsafe tool call at step 4 after the model has ingested tool results an attacker controlled (indirect prompt injection via retrieved content or tool output). Gate every side effect, not just the first one.
- **Treating a validation failure like a transient error and blindly retrying.** As noted above, a policy violation is usually a systematic response to the input, not noise. Retry the transient; repair or reject the systematic. Confusing the two either burns budget retrying a call that will never pass, or — worse — retries with slightly randomized sampling until one attempt slips past the guardrail by luck, which is a much scarier failure mode than it sounds.
- **Logging the outcome but not the reasoning.** "Rejected" with no field for *which rule fired* or *what the raw output was* makes the log useless for the audit you'll eventually need to run when someone asks "how did this get through" or "why did this legitimate request get blocked."
- **Letting the guardrail itself become an unvalidated side-effect trigger.** If your escalation queue auto-approves after a timeout, or your "judge" model call can itself be prompt-injected via the content it's judging, you've just moved the trust boundary, not enforced one.

## Terms used

- **Guardrail** — a check, gate, or policy applied to model input or output before it is trusted, with a defined action (pass/reject/escalate) on each outcome.
- **Input guardrail** — validation applied to content going into the model call (user text, retrieved documents, prior tool outputs).
- **Output guardrail** — validation applied to the model's response before any side effect derived from it is allowed to execute.
- **Structural validation** — checking that output conforms to an expected schema or type (see Lesson 3).
- **Semantic/policy validation** — checking that output satisfies business rules or safety policy beyond mere shape.
- **Judge model** — a second (often smaller/cheaper) model call used to score or approve the first model's output against a rubric, when a hard-coded rule isn't feasible.
- **Risk tier** — a classification of an action by blast radius and reversibility, used to decide how much guardrail weight and what escalation path it gets.
- **Escalation** — routing an ambiguous or high-stakes model output to a human reviewer instead of auto-executing or auto-rejecting.
- **Blast radius** — the scope of damage if a given action executes incorrectly; the primary variable driving risk-tier assignment.
- **Prompt injection** — content (in user input or retrieved/tool data) crafted to override the model's intended instructions; a primary target of input guardrails (technique detail: ai-safety-and-guardrails).
- **Side effect** — any action outside the model call itself that changes state — a database write, an email send, a payment, a file deletion.

## Going deeper

- **ai-safety-and-guardrails** (cross-link) is where the actual *techniques* for detecting prompt injection, PII leakage, and unsafe content live — classifiers, canary tokens, structured-vs-untrusted content separation. This lesson is the *pipeline placement and policy* layer that sits on top of those techniques: where the checks run, what happens to their verdict, and how that verdict becomes a pass/reject/escalate decision tied to a real side effect.
- **rag** (cross-link, Lesson 4 territory) matters here because retrieved documents are exactly the kind of untrusted content that needs to pass through an input guardrail before it reaches the prompt — a poisoned or adversarial document in your retrieval corpus is a live injection vector, not a hypothetical one.
- Read up on the difference between **allowlist and denylist security models** generally (it's a decades-old idea from network firewalls and web input sanitization, not new to LLMs) — the same reasoning about enumerability applies almost unchanged.
- If your feature involves financial, medical, or legal side effects, look into your organization's or industry's existing **human-in-the-loop approval requirements** — in many regulated domains the escalation tier isn't optional design taste, it's a compliance requirement, and the guardrail policy document doubles as your evidence of due diligence.

## Check yourself

<details>
<summary>Q1: A model call returns a JSON object that passes your Pydantic/Zod schema validation perfectly. Is it now safe to execute the side effect it describes? Why or why not?</summary>

Not necessarily. Schema validation only confirms *structural* correctness (right shape, right types). It says nothing about whether the values are semantically safe or within business rules — a schema-valid `transfer_funds` call can still specify an attacker's account or an amount exceeding the balance. Structural and semantic/policy validation are separate checks; both are required before a side effect fires.
</details>

<details>
<summary>Q2: Why is a pass/fail binary gate insufficient for most real guardrail policies? What's the third state, and what does it buy you?</summary>

Real traffic has a middle band that's neither clearly safe nor clearly unsafe — plausible but consequential. A binary gate forces a choice between a loose bar (lets risky things through) and a tight bar (blocks legitimate requests, frustrating users). The third state is **escalation** — routing ambiguous or high-stakes cases to a human reviewer — which lets the automatic bar be set conservatively (protecting the business) while still serving the middle band through a human rather than an outright rejection.
</details>

<details>
<summary>Q3: Why is retrying a call that failed a policy/output validation check usually the wrong move — and what should you do instead?</summary>

A policy violation is typically a systematic response to the input, not transient noise like a timeout — retrying with the same prompt will likely reproduce the same violation. The correct responses are: repair (re-prompt naming the specific violation, per the Lesson 3 pattern) or reject with a specific reason. Blindly retrying either wastes budget or, worse, keeps sampling until a violating output randomly slips past the guardrail.
</details>

<details>
<summary>Q4: Why is an allowlist ("what this feature is in scope for") generally a stronger input guardrail than a blocklist ("banned phrases/words")?</summary>

You cannot enumerate every phrasing an attacker or creative user might use to smuggle an out-of-scope or injected instruction into the prompt — blocklists lose that arms race. You *can* enumerate what the feature is actually supposed to do, and a scope check against that positive definition is far harder to argue around than a list of forbidden patterns.
</details>

<details>
<summary>Q5: In a multi-step agent loop, is validating the model's output once at the start of the loop sufficient? Why or why not?</summary>

No. Each step's output needs its own gate before its side effect fires. Later steps in the loop may ingest tool results or retrieved content that an attacker controls (indirect prompt injection), which can produce an unsafe action at step 4 even though step 1 looked completely safe. Guardrails need to sit at every side-effect boundary, not just the entry point.
</details>

## TL;DR

- Model output is untrusted input in a different costume — schema-valid is not the same as safe.
- Guardrails run in two places: **input** (before the call — scope/injection/PII) and **output** (after the call, before any side effect).
- Output validation has two layers: **structural** (schema, cheap, deterministic — do this first) then **semantic/policy** (business rules, usually plain code; reserve a judge-model call for what rules genuinely can't cover).
- Every gate needs three outcomes, not two: **pass / reject / escalate to human** — escalation is what makes a conservative auto-reject bar viable without frustrating every ambiguous legitimate request.
- Classify actions into **risk tiers by blast radius and reversibility** first; let that tier decide how much guardrail weight and what escalation path an action gets. Don't apply uniform guardrail weight to everything.
- A guardrail-triggered failure is usually **systematic, not transient** — repair or reject it (Lesson 3/7 territory), don't blind-retry it.
- In multi-step loops (Lessons 5 and 6), gate **every** side effect, not just the first model response — later steps can be poisoned by earlier tool/retrieval output.
- Log the full gate decision — inputs, outputs, which rule fired, who approved an escalation — not just pass/fail. That log feeds your observability layer (Lesson 10) and is your audit trail.
- Prefer allowlists (what's in scope) over blocklists (what's forbidden) for input guardrails — enumerable positives beat trying to enumerate infinite creative negatives.
- Detailed injection/PII/content-safety *techniques* live in ai-safety-and-guardrails; this lesson is the *pipeline and policy* layer that decides where those checks run and what happens to their verdict.
