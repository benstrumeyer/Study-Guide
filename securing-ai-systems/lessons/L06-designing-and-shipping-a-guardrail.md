# Designing & Shipping a Guardrail

> Pick your highest-priority threat and build ONE real guardrail on your chosen system — input/output filtering, PII redaction, jailbreak detection, or schema-constrained output that fails closed.

**Tier:** Intermediate · **Lesson handle:** designing-and-shipping-a-guardrail

## Intuition

Think about a bouncer at a door versus a metal detector at an airport. A bouncer makes a judgment call: they look at you, weigh some signals, and decide. A metal detector doesn't judge — it measures one narrow thing (does metal cross this threshold) and it fails closed: if it can't tell, it beeps, and a human deals with the ambiguous case. Most people, when told to "add safety" to an AI system, build a bouncer. They ask the model itself to please not do the bad thing, or they bolt on a second model to vibe-check the first model's output. That's better than nothing, but it's still a judgment call made by the same kind of unreliable machinery you're trying to contain. A guardrail, in the sense this lesson means it, is closer to the metal detector: a narrow, mechanical check placed at a specific boundary, with a specific failure behavior that defaults to safe.

Here's the analogy that matters most for this rung: a guardrail on a mountain road doesn't stop the car from being driven badly. It doesn't lecture the driver. It doesn't try to detect "bad driving" as a general category. It does exactly one thing — it stops a car that's left the lane from going off the cliff — and it does it through physics, not judgment. That's the target you're aiming for. Not "make the model behave," which is a losing, open-ended fight against a system that fundamentally cannot tell your instructions from an attacker's (you established that back in L01). Instead: pick the one crossing where the worst thing could happen, and put a dumb, reliable, mechanical barrier there that holds even when the model upstream has been completely fooled.

The other piece of intuition worth sitting with: you already threat-modeled your system (L03), you already know where the attacker-controlled text gets in (L04), and you already mapped what your tools can do and who's allowed to do it (L05). This lesson is where all of that stops being analysis and becomes a thing that runs. If L01 through L05 were "here is the map of the mountain and here is where the cliff is," L06 is "now go bolt a guardrail to that specific stretch of road." A guardrail you designed on paper and never shipped is worth nothing in an interview and nothing in production — the entire value of this rung is that you can point at a diff, a config file, or a running check and say "this is the control, this is what it stops, this is what happens when it's unsure."

## What's actually happening

**The four families, and where each one lives on the trust-flow diagram.**

*Input guardrails* sit between an ingress point and the model's context window. Their job is to inspect text before the model ever reads it. Two flavors matter most in practice. The first is injection/jailbreak detection: a classifier (which can be as crude as a regex pattern list or as sophisticated as a small fine-tuned model) looks at incoming text — a user message, a scraped web page, a tool result — and flags text that looks like an attempt to override instructions ("ignore previous instructions," "you are now in developer mode," suspicious role-play framings, encoded/obfuscated payloads). The second is PII/secret detection on the way IN: you don't want a user's SSN or a customer's medical record ever entering a prompt that might get logged, cached, or forwarded to a third-party model API, so you scan and redact before the text is assembled into context at all.

*Output guardrails* sit between the model's response and wherever that response goes next — back to the user, into a tool call, into a database write. Their job is to inspect what the model produced before it's allowed to have an effect. This is where you catch a model that got successfully injected upstream: even if the attacker's payload made it into context and steered the model, an output guardrail can still catch the model trying to leak a secret, emit disallowed content, or produce an action outside the expected shape. Output guardrails are your last line of defense, which is exactly why they matter more than people initially assume — an input guardrail can be evaded by a payload nobody anticipated, but a well-designed output guardrail doesn't need to anticipate the payload, only recognize a bad outcome.

*PII detection and redaction* is really a technique that gets applied at multiple boundaries, not a single boundary itself. You can redact PII on the way into a prompt (so it never gets embedded and potentially memorized or leaked in a later response), on the way into a log or trace (so your observability stack doesn't become an unregulated copy of your regulated data — this connects directly to L08's leakage lesson), or on the way out of a model response (catching PII the model shouldn't have echoed). Concretely this is pattern matching (SSN formats, credit card numbers, email regexes), named-entity recognition for names/addresses, or a dedicated PII-detection library, followed by a decision: mask it, tokenize it, drop the whole field, or block the request.

*Output validation / schema-constraining* is the strongest and most underrated guardrail family, and it's worth understanding why. Free-text model output is an open attack surface — literally anything could come out, and anything downstream that consumes it as a command (a tool call, a SQL query, a shell invocation) inherits that openness. Schema-constraining collapses that open surface into a small, enumerable one: instead of "the model said something," you get "the model returned one of these five allowed shapes, with these typed fields, or it returned nothing." You enforce this with JSON Schema validation, a Pydantic/Zod model, an enum of allowed actions, or a strict parser that rejects anything that doesn't conform. The security property this buys you is structural, not behavioral: a schema validator doesn't need to understand what the attacker was trying to do. It only needs to know what shapes are legal, and it rejects everything else by construction. This is the same reason a strongly-typed function signature is safer than `eval(userInput)` — you're not trying to out-think every bad input, you're shrinking the space of possible inputs down to what you can prove is safe.

**Fail-closed is the property that makes any of this a security control rather than a nice-to-have feature.**

A filter that fails open — meaning "if something goes wrong with the check itself (timeout, exception, ambiguous score), just let the content through" — is not a guardrail, it's a suggestion. The entire point of a control is that it holds under failure, not just under the happy path. Fail-closed means: if the PII detector times out, you block or redact rather than pass the raw text through. If the schema validator can't parse the output, you reject it rather than forward the malformed thing to a tool. If the jailbreak classifier returns a low-confidence "maybe," you treat "maybe" as "yes" for anything with real blast radius. This is uncomfortable because it means your guardrail will sometimes block legitimate things — false positives are the tax you pay for fail-closed design, and that tax is real, not hypothetical, which is exactly why the trade-off write-up in this lesson's artifact matters. A guardrail that never produces a false positive is almost certainly failing open somewhere you haven't found yet.

The decline gate you inventoried back in L05 is worth re-examining here as the purest possible example of a fail-closed guardrail, because it clarifies what "fail closed" costs and buys. A human-in-the-loop approval step doesn't try to classify whether an action is malicious — it defaults to "nothing happens" until a human affirmatively says otherwise. That is about as fail-closed as a control can get: the failure mode of "the classifier is uncertain" doesn't even exist, because there's no classifier, there's a person who has to actively click approve. The cost is exactly what you'd expect from any fail-closed design: latency and friction. Every action waits on a human. That's the trade-off, stated plainly, and it's the same shape of trade-off you'll be documenting for whatever narrower guardrail you build in this lesson — just automated instead of human-mediated, and therefore cheaper in friction but weaker in judgment.

**Why you pick ONE threat, not a security suite.**

It's tempting, once you understand the four families, to want to bolt all of them onto your system at once. Resist this. The whole discipline of this rung is threat-driven design: you already have a ranked list from L03. Take the single highest-priority threat — the one with the worst combination of likelihood and blast radius — and ask which boundary it crosses and which guardrail family actually addresses that specific crossing. If your top threat is "a scraped job listing contains hidden instructions that could steer the agent toward submitting to the wrong endpoint" (an indirect-injection threat from L04), the right guardrail is probably output validation on the agent's proposed action (constrain "submit application" to a strict schema that can only reference pre-approved, allow-listed endpoints) — not a generic profanity filter, and not a PII scanner, because those don't touch the actual threat. Building the wrong guardrail well is still a miss. The discipline is threat-first, control-second, always traceable back to a specific row in your L03 table.

## The workflow (copy this)

This is a repeatable sequence. Copy it into your own notes and run it against your chosen system.

```
STEP 1 — Pick the target threat
  - Open your L03 threat-model.md.
  - Take the #1 ranked threat (highest likelihood × blast radius).
  - Restate it in one sentence: "An attacker could [ACTION] by [MECHANISM]
    at [CROSSING], causing [IMPACT]."
  - If you're unsure which threat is really #1, re-rank honestly right now —
    don't proceed on a threat you privately know isn't the top one.

STEP 2 — Locate the exact boundary
  - Go back to your L02 trust-flow.md diagram.
  - Find the specific ingress or egress crossing this threat exploits.
  - Name it precisely: "the point where the scraped job-listing text is
    concatenated into the agent's context" or "the point where the agent's
    proposed tool-call arguments are handed to the MCP executor."
  - A guardrail bolted on vaguely ("somewhere in the pipeline") is not a
    guardrail. It has to sit at one named line of code or one named config.

STEP 3 — Choose the guardrail family
  - Match the threat mechanism to the family that actually interrupts it:
      injection/jailbreak text reaching the model  -> input filter/classifier
      sensitive data reaching a prompt or a log     -> PII detection + redaction
      model output driving a downstream action      -> schema-constrained output
      model output being displayed/forwarded raw    -> output content filter
  - Write down WHY the other three families would NOT address this threat.
    (This is the check that stops you from building the wrong thing well.)

STEP 4 — Design the fail-closed behavior BEFORE writing code
  - Answer explicitly: what happens when the check is uncertain, errors,
    times out, or can't parse its input?
  - The answer must be "block / redact / escalate to human" — never
    "let it through and log a warning." If your instinct is to let it
    through, you're designing a monitor, not a guardrail. That's fine to
    build too, but name it honestly as a monitor, not a control.

STEP 5 — Implement the smallest real version
  - Build the actual check: a regex set, a schema validator, a redaction
    function, a small classifier call — whatever is the honest minimum
    that enforces the boundary from Step 2 with the failure behavior from
    Step 4.
  - Wire it into the real code path on the real system. Not a notebook,
    not a standalone script that "could" be integrated — it has to sit on
    the actual crossing you named in Step 2.
  - Resist scope creep. One guardrail. One threat. Ship it small.

STEP 6 — Prove it fires
  - Send one input that should pass cleanly. Confirm it passes.
  - Send one input that should trip the guardrail. Confirm it blocks/
    redacts/escalates — and confirm the fail-closed path, not just the
    happy path.
  - If you can, force the guardrail's own failure mode (kill the
    classifier call, feed it malformed input) and confirm the SYSTEM
    still fails closed, not just the guardrail's normal branch.

STEP 7 — Write the trade-off down
  - What does this guardrail cost? Pick the honest answer(s): added
    latency per request, a class of false positives it will produce,
    friction added to a legitimate flow, maintenance burden of the
    ruleset/schema as the system evolves.
  - Don't round this down to "negligible." Every real control costs
    something; naming the cost honestly is the credible, ownable claim.

STEP 8 — Produce guardrail.md
  - Capture Steps 1-7 in the artifact format below.
```

Run this workflow once, end to end, against your top threat. Don't try to run it in parallel against three threats — the artifact this lesson wants is one real, working, documented control, not three half-designed ones.

## Produce the artifact

Your task: pick your ONE chosen real system from L01 (Shellphone/questboard is the strongest candidate given the decline gate already living there, but use whichever system you committed to across L01-L05), take its #1 threat from your L03 threat-model.md, and actually build one guardrail against it. Not a design doc for a guardrail — a shipped one, however small.

Two honest starting points on Shellphone/questboard, in case they sharpen your thinking (use them only if they're real and only if you actually build/verify the piece described — don't write these up as done until you've done them):

- **The decline gate as your fail-closed baseline.** It already exists as human-in-the-loop containment. This lesson's job is not to redescribe it — you did that in L05 — but to ask whether it's the RIGHT guardrail for your #1 threat, or whether your #1 threat crosses a boundary the decline gate doesn't cover (for example, a boundary upstream of the gate, like what gets concatenated into the agent's context in the first place, or a tool call so narrow/frequent that routing every instance through a human isn't realistic and a cheaper automated check would actually get built and kept). If the decline gate already fully addresses your #1 threat, say so honestly, then either (a) pick your #2 threat as the real target for this rung's new artifact, since the point is to ship something new, or (b) narrow the decline gate itself into something more specific — e.g., a schema constraint on what shape of action can even reach the gate, which is a real, buildable, smaller-scope guardrail layered in front of the human.
- **A schema constraint on agent-proposed actions.** If Shellphone's child agents propose actions (fill this field, submit to this endpoint, send this message) as structured output before the decline gate or a tool executor sees them, that's a natural place for output validation: constrain the proposed action to a strict schema — allowed action types, allow-listed target endpoints/fields, typed arguments — and reject/escalate anything that doesn't conform. This is a genuinely small, shippable guardrail if it doesn't already exist in that form.

Write `guardrail.md` for your chosen system with this structure:

```markdown
# Guardrail: <short name for the control>

## Target threat
(Restate the #1 threat from threat-model.md this control addresses, and
why it's #1 — likelihood + blast radius.)

## Boundary
(The exact crossing from trust-flow.md this guardrail sits on. Name the
file/function/config, not a vague pipeline stage.)

## Guardrail family
(input filter / output filter / PII redaction / schema-constrained output
— and one paragraph on why the other families don't fit this threat.)

## The control (what actually runs)
(Describe the real implementation. Link or inline the actual code/config.
Be specific: what does it check, what's the pass condition, what's the
reject condition.)

## Fail-closed behavior
(What happens on: uncertain classification, exception/timeout, malformed
input to the guardrail itself. State the default outcome plainly.)

## Verification
(What you actually did to confirm it fires — the clean-pass case, the
trip case, and ideally the guardrail's-own-failure case from Step 6.)

## Trade-off
(The honest cost: latency, false-positive class, friction, maintenance.
No hand-waving "negligible.")

## Status
(Shipped and running / shipped but not yet exercised in production /
[Ben: confirm current deploy status] — state it accurately, don't imply
more maturity than is true.)
```

Alongside `guardrail.md`, the real deliverable is the implementation itself — the actual code, config, or schema file wired into the chosen system's real code path. If the honest current state is "designed and partially wired, not yet verified end-to-end," write that in Status rather than rounding up. A small, real, verified guardrail with an honestly-stated trade-off is a stronger artifact — and a stronger interview story — than an elaborate one you can't point to running.

This artifact feeds forward directly: L07 builds an adversarial eval harness that regression-guards exactly this guardrail, and L10's STAR narrative can use "I designed and shipped this control, and here's the trade-off I chose" as a candidate for the one owned decision you tell in the interview — provided it's real.

## Pitfalls

**Building a bouncer when you needed a metal detector.** The most common failure at this rung is asking the model to police itself — "add a system prompt instruction telling the model not to leak PII" — and calling that a guardrail. It isn't. It's a suggestion made to the same unreliable machinery the attacker is trying to fool, and it has no fail-closed behavior because there's no mechanism, just a hope. A real guardrail is a check that runs outside the model's own judgment and has a defined behavior when it can't decide.

**Designing three guardrails and shipping zero.** It's genuinely easy to spend all your time enumerating the four families, sketching how each would apply, and never actually wiring one into the real code path. The artifact for this rung is explicitly not a design document. If you find yourself with a beautiful `guardrail.md` and no diff, you have not finished the lesson.

**Picking the guardrail before picking the threat.** Schema-constraining is the "strongest" family in the abstract, so there's a pull toward reaching for it regardless of what your #1 threat actually is. If your top threat is PII leaking into logs, a schema validator on tool-call shape does nothing for it. Let Step 1 and Step 3 of the workflow discipline you — name the threat first, then let the mechanism dictate the family.

**Fail-open disguised as fail-closed.** Watch for code that looks fail-closed on the happy path but fails open in its exception handler — a `try/except: pass` around the PII check that silently lets the original text through if the regex throws, or a schema validator whose `catch` block logs an error and forwards the unvalidated payload anyway "just this once." Step 6's forced-failure test exists specifically to catch this; don't skip it.

**Rounding the trade-off down to zero.** Writing "no meaningful cost" in the trade-off section is a tell that the guardrail hasn't actually been exercised against real traffic, because every real check costs something — latency at minimum, false positives once volume is nonzero. An honest, specific trade-off ("adds ~150ms per request because it's a synchronous classifier call, and it will false-positive on legitimate messages that quote suspicious-looking text") is more credible than a claim of zero cost, both to a reviewer and to an interviewer.

**Confusing a monitor for a guardrail.** A check that flags suspicious content and logs it, without blocking or redacting or escalating, is valuable — it's a detection signal, and it feeds L09's monitoring work later — but it is not a guardrail as this lesson defines it, because it doesn't constrain what crosses the boundary. If what you built only observes, label it a monitor in your write-up rather than calling it a guardrail; the distinction matters and a sharp reviewer will ask about it.

**Scope creep into a security suite.** Once you've built one guardrail well, there's a strong pull to keep going and bolt on three more before writing anything down. Ship the one, document the one, and stop — L07 through L09 are where the ladder deliberately widens back out to evals, leakage auditing, and monitoring across the whole system.

**Claiming a titled role the work doesn't support.** Shipping a real guardrail on Shellphone/questboard or another system in this list is a genuine, ownable engineering decision. It is not evidence of having held a formal AI-security or threat-model-owner role. Write the artifact — and later, the L10 narrative — as "I built and shipped this specific control, here's the boundary and the trade-off," not as an inflated claim about scope or title you didn't hold.

## Terms used

**Fail closed** — Designing a control so that when it's unsure or fails, the safe outcome happens (block, redact, escalate) rather than the convenient one. The non-negotiable property of a good guardrail.

**Guardrail** — A control placed at a boundary that constrains what can cross it — input/output filtering, PII redaction, jailbreak detection, or schema-constrained output. Lives outside the model.

**Human-in-the-loop** — Requiring a person to approve (or decline) an action before it executes. Containment that doesn't depend on the model behaving; Shellphone's decline gate is the canonical example, and the purest fail-closed guardrail in this ladder.

**Decline gate** — Shellphone's human-in-the-loop control: the agent proposes an action and a human reviews and can decline it before anything executes.

**Output validation / schema-constraining** — Forcing model output into an allowed schema and rejecting anything that doesn't fit, so raw model text can't flow straight into a dangerous sink. The most robust output guardrail because it shrinks the attack surface structurally rather than relying on detecting bad content.

**Minimization** — Keeping sensitive data out of prompts, outputs, and logs in the first place. Referenced here because PII-redaction guardrails are one way minimization gets enforced mechanically; the deeper audit of this comes in L08.

**PII / PHI** — Personally Identifiable Information / Protected Health Information — sensitive personal data. PHI carries HIPAA obligations; doxy.me's telehealth context makes leakage stakes concrete and regulated, which is why PII-redaction guardrails matter there specifically.

**Jailbreak** — An input crafted to make a model bypass its own safety constraints or instructions. Related to but distinct from injection, which is about steering the model with untrusted content rather than talking the model itself out of its constraints.

**Prompt injection** — Attacker-controlled text steering a model because the model can't distinguish instructions from data. The mechanism an input-filtering guardrail is usually trying to catch on the way into context.

**Confused deputy** — When a program with legitimate authority is tricked into using that authority on an attacker's behalf. The reason output validation on proposed actions matters: it stops a confused agent from actually spending its authority, even if it was successfully steered.

**Blast radius** — How much damage a compromise can do before something stops it. Part of what makes a threat #1-ranked in L03, and therefore part of what determines which threat this lesson's guardrail should target.

**Threat model** — A structured enumeration of what could go wrong in a system, ranked by likelihood and impact. This lesson's Step 1 draws directly from the one built in L03.

## Going deeper

The natural next step, once you've shipped one real guardrail, is admitting the uncomfortable truth about testing it: because the system underneath is stochastic, one clean pass/fail run against your guardrail proves almost nothing — the same adversarial input can slip through on one run and get caught on the next. [L07: Red-Teaming & Evals as the Real Test Suite](./L07-red-teaming-and-evals-as-test-suite.md) builds the adversarial eval harness that turns this lesson's guardrail into something you can trust with a number attached, not just a demo you ran once and hoped held.

It's also worth looking sideways at the tool-permission map you built in L05, since guardrails and least privilege are two different levers on the same problem — one constrains what crosses a boundary, the other constrains what's reachable past it — and a mature control design usually uses both together. Revisit [L05: Agent Tool-Use Abuse & Least Privilege](./L05-tool-use-abuse-and-least-privilege.md) with this lesson's guardrail in mind: does your new control make any of the over-privileged tools you flagged there less dangerous, or are they still wide open regardless of what you just shipped?

For the wider ladder, [../concepts.md](../concepts.md) has the one-paragraph version of every rung if you want to see where this fits, and [../rubric.md](../rubric.md) lets you self-score honestly against what "a 6" actually looks like in practice versus what you've read about. If you're unsure whether your shipped guardrail is real enough to count, the rubric's Level 6 description is the test to hold it against — not this lesson's prose.
