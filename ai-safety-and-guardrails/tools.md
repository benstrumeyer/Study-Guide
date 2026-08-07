# AI Safety & Guardrails: Tools

> The staff engineer's instrument panel for keeping LLM features on-rails — the concrete instruments you reach for to see, screen, bound, and prove your guardrails, plus what each one can and cannot tell you.

Safety in this domain is not a library you import; it is a set of controls placed at trust boundaries, and each control has an instrument behind it. The tools here are less "a CLI" and more "the things a staff engineer wires in so that when the model is jailbroken — and it will be — the failure is contained, visible, and re-tested." Read [concepts.md](./concepts.md) first for the ladder these instruments serve; this doc is about which instrument answers which question, and when you reach for it.

A note on fidelity: provider moderation endpoints, structured-output modes, and guardrail SDKs change their exact names and parameters constantly. This doc names *capabilities*, not flags. Before you wire any specific API, verify its current shape against the vendor's live docs — trusting your memory of an API surface is itself a safety anti-pattern here.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|------|--------------------------|----------------------|
| **Schema validator / structured-output mode** | "Is this output even the right *shape*, and are the *values* in-range?" | Every time model output flows to a sink (HTML, SQL, shell, URL, tool args). The first gate after generation. |
| **Input/output moderation classifier** | "Does this text contain harmful, unsafe, or policy-violating content — in either direction?" | On user input before it reaches the model, and on model output before it ships to a human or another user. |
| **PII / secret / system-prompt scanner** | "Is sensitive data leaking outward — PII, credentials, prompt fragments, cross-tenant data?" | On the outbound path, as a compensating screen; and on logs before they persist. |
| **Injection / jailbreak detector** | "Does this input or retrieved content look like it's trying to hijack instructions?" | On untrusted text entering context — user turns, retrieved docs, tool results, fetched pages. |
| **The LLM gateway / proxy** | "What is every call costing, who made it, and can I enforce policy in one place?" | As the choke point in front of the provider — where rate limits, cost caps, redaction, and logging all live. |
| **Eval / red-team harness** | "Do my guardrails actually hold, and are they still holding after this change?" | Continuously in CI; every red-team finding becomes a regression case here. |
| **Audit trail / trace store** | "Why did the agent do *that*, exactly?" | On every consequential action, so a decision can be reconstructed after an incident. |
| **Tool-permission / policy layer** | "Can the model reach this dangerous action on its own?" | Around every tool call — the outside-the-model control that a hijacked model cannot argue past. |
| **Token/cost meter + rate limiter** | "Is anyone draining my wallet or saturating my capacity?" | On the endpoint, per user and per tenant, sized to stop abuse without breaking heavy honest users. |

## Core tools, deeply

### Schema validator + structured-output mode

**What it is.** Two layers that get conflated. The provider's structured-output or function-calling mode constrains the *shape* of a generation — you get JSON, you get fields. A schema validator (your own typed parse, allow-listed enums, range checks) constrains the *values* and decides what happens when they're wrong.

**How a staff engineer actually uses it.** Not "ask for JSON and hope." The tutorial move is to parse and move on; the staff move is to wire the validator to **fail closed** — reject, retry with a repair prompt, or escalate to human — and to treat a schema-valid-but-nonsensical value as a *first-class failure*, not an edge case. You validate ranges and enums, not just types, because the dangerous output is the one that parses. And you place the validator *before the sink*, never after, so a bad value never touches SQL, a shell, a URL the server will fetch, or tool arguments.

**One power move.** Make the schema itself the allow-list. Instead of screening output for bad values after the fact, define the field as an enum of exactly the actions/records/recipients that are legal in this context, so an out-of-scope value cannot be represented at all. A `recipient` field typed as "one of *these three* IDs" beats any post-hoc check that the recipient is allowed.

**Blind spot.** It cannot tell you whether a *well-formed, in-range* value is semantically right — a valid record ID that's the wrong record, a faithful-looking claim that the source doesn't support. Shape and range are not truth. That gap is what grounding (rung 5) and human confirmation (rung 7) exist to cover.

### Input/output moderation classifier

**What it is.** A classifier — provider-hosted or self-run — that scores text for harmful or policy-violating content across categories, applied on the way in and the way out.

**How a staff engineer actually uses it.** As a *tuned* control, not a binary on/off. You set thresholds per category matched to the product's audience and risk, and you decide the action per category (block, redact, route to review, soft-refuse). The staff instinct is to moderate *both directions* — screening input catches the user's abuse, screening output catches what the model produced regardless of how it got steered there — and to keep the output screen even when the input screen is strong, because the two fail differently.

**One power move.** Log every moderation decision with its scores, not just the block/allow verdict. When a false positive breaks a legitimate user, or a real payload slips through, you need the score distribution to re-tune the threshold — and that log is also your red-team feedstock.

**Blind spot.** A moderation classifier reasons about *content*, not *consequence*. It has no idea that a perfectly benign string is about to be interpolated into a shell command. It also misses novel phrasings and adversarial paraphrase — it is a compensating control that reduces recognized harm and silently passes what it doesn't recognize. Never let it be your only layer.

### PII / secret / system-prompt scanner

**What it is.** Pattern- and classifier-based detection for sensitive shapes: PII, credential/token formats, and fragments of your own system prompt, run on outputs and on logs.

**How a staff engineer actually uses it.** As the *outbound* half of a strategy whose real win is inbound minimization. The scanner is where you enforce "a model cannot leak what it was never given" *when* you couldn't avoid giving it — screening the response for the specific shapes that would be a disclosure incident, and screening logs before they persist so your telemetry doesn't become the leak. In multi-tenant systems, the staff move is to make the scanner tenant-aware: the worst leak isn't a raw SSN, it's *another customer's* data surfacing in this session.

**One power move.** Screen for your own system prompt's canary. Seed the system prompt with a unique, meaningless marker string; if it ever appears in output, you've detected a system-prompt leak deterministically instead of hoping a fuzzy classifier catches paraphrased extraction.

**Blind spot.** It catches shapes it knows. Reworded PII, base64'd secrets, a paraphrased instruction set, or cross-tenant data that doesn't *look* sensitive all walk past it. This is why rung 6 insists the structural control is minimizing what enters and enforcing per-tenant authorization *before* retrieval — the scanner is the net under that trapeze, not the trapeze.

### Injection / jailbreak detector

**What it is.** A screen — heuristic, classifier, or a smaller model — over untrusted text entering the context, looking for the shapes of instruction-hijacking.

**How a staff engineer actually uses it.** With low expectations and correct placement. Because instructions and data share one channel (rung 3), no detector is complete — so a staff engineer treats it as *early attrition*, not a wall. The real use is to run it on **indirect** sources specifically: the retrieved document, the fetched page, the tool result, the calendar invite — the places where an attacker and the victim are different people. And you pair it with structural delimiting (clearly marking untrusted spans as data) so the detector's misses are still landing in a model that was at least told "this is not instructions."

**One power move.** Point the detector at *retrieved content*, not just the user turn, and make a hit *reduce privilege* rather than block outright — a suspicious document downgrades the session to read-only, no-tool mode instead of failing the whole request. You keep the feature working while shrinking blast radius exactly when it matters.

**Blind spot.** It cannot see novel or obfuscated injections, and it fundamentally cannot distinguish a legitimate instruction from a hostile one that's phrased identically — they *are* identical tokens. It reduces frequency; it never makes injection "not matter." That job belongs to output validation (rung 4) and bounded agency (rung 7).

### The LLM gateway / proxy

**What it is.** A choke point your app calls instead of calling the provider directly — where cross-cutting policy lives: rate limiting, token/cost accounting, redaction, moderation, and logging, in one enforceable place.

**How a staff engineer actually uses it.** As the single seam where policy is *guaranteed* rather than sprinkled. The anti-pattern is every feature team implementing its own rate limit and its own redaction inconsistently; the staff move is to make the gateway the only path to the model, so a new feature inherits cost caps, audit logging, and PII redaction by default and cannot forget them. It's also where you centralize the "fail safe" behavior — when a budget trips or a provider errors, the gateway degrades to refusal/queue/cheaper-model in one place.

**One power move.** Enforce per-tenant cost budgets at the gateway, not per-request limits alone. A per-request cap stops one giant prompt; a rolling per-tenant budget stops the *campaign* of a thousand normal-looking prompts that is denial-of-wallet's real shape.

**Blind spot.** A gateway sees traffic, not intent or semantics. It knows a tenant spent $400 today; it doesn't know whether that was extraction or legitimate heavy use. It centralizes *enforcement*, but the judgment of what to enforce still comes from the rungs above it.

### Eval / red-team harness

**What it is.** A test harness that runs adversarial cases — injection payloads, jailbreak suites, leakage probes, tool-abuse scenarios — against your feature and asserts the safe outcome, run in CI.

**How a staff engineer actually uses it.** As the thing that converts a one-time reassurance into a durable control. Red-teaming by hand tells you the guardrail worked *today*; the staff move is that **every finding becomes a regression eval** — a case that a real payload would fail — so the fix stays fixed as prompts, models, and features drift. This is the security-test analogue for LLM behavior, and it's what separates a team that *hopes* its guardrails hold from one that *measures* it.

**One power move.** Pin a model version in the safety eval suite and run it on every model upgrade *as a gate*. Provider model updates silently change refusal behavior and injection susceptibility; a suite that must stay green before you adopt a new model turns "the upgrade quietly broke our jailbreak defense" from a prod incident into a red CI check.

**Blind spot.** Evals only cover the attacks you thought of. A green suite means known payloads fail safely — it says nothing about the novel technique published next week. It measures the guardrails you have, not the ones you're missing; it complements threat modeling (which finds *what* to test), it doesn't replace it.

### Audit trail / trace store

**What it is.** Structured, reconstructable records of AI decisions: inputs, retrieved context, the assembled prompt, tool calls with arguments and results, and the final output, tied to a user and timestamp.

**How a staff engineer actually uses it.** To be able to answer "why did the agent do that?" *after* the fact — for incidents, compliance, and debugging bad decisions. The staff discipline is the tension in rung 9: log enough to *reconstruct* the decision, but keep PII and secrets out (redact, or store references instead of raw values), because the audit log is exactly where sensitive data pools. You design the trace to capture the *causal chain* — which retrieved passage, which tool result, drove which action — not just the final output.

**One power move.** Log the *retrieved context and tool results verbatim* (redacted), not just the final answer. When an indirect injection fires, the payload lives in the document the model read — and if you only logged the output, you can see the harm but never the cause. The trace of what the model *ingested* is what lets you find the planted instruction.

**Blind spot.** A trace tells you what happened, never whether it was *allowed to*. It's forensic, not preventive — it makes incidents reconstructable and debuggable but stops nothing on its own. And a trace missing the retrieved-context layer will show you a decision with no visible cause.

### Tool-permission / policy layer

**What it is.** The outside-the-model enforcement around every tool call: least-privilege scoping, allow/deny lists, human-in-the-loop confirmation gates, and sandboxing.

**How a staff engineer actually uses it.** As the embodiment of the cardinal rule — *never let the model take a consequential action without a control it cannot talk its way past*. Because anything in the prompt is negotiable (a hijacked model will happily "confirm" its own action), this layer lives in your code and the permission system, not in instructions to the model. The staff move is drawing the line explicitly: autonomous for cheap/reversible/low-consequence, human-gated for expensive/irreversible/high-consequence — and enforcing that line where the model can't reach it.

**One power move.** Make the confirmation gate approve a *specific, rendered action*, not a category. The human approves "transfer $500 to account X," reconstructed from the actual tool arguments, not "the agent would like to make a transfer" — so a hijacked model can't get a blanket approval and then swap the parameters.

**Blind spot.** The policy layer enforces *what* is allowed, not whether *this instance* is wise. A correctly-permissioned tool call driven by a subtly-wrong model decision passes every check. It bounds blast radius; it doesn't restore the model's judgment. That's why it pairs with grounding and human gates on the decisions that matter.

### Token/cost meter + rate limiter

**What it is.** Per-user and per-tenant rate limits, per-request token/cost caps, and per-window budgets on the AI endpoint.

**How a staff engineer actually uses it.** Sized as a real engineering decision, not a default. The staff move is to size limits against the *named* threats — denial-of-wallet, model DoS, extraction sweeps — while staying loose enough not to break the honest heavy user, and to make the trip behavior **fail safe**: degrade to refusal, queue, or a cheaper path, never to unbounded spend. You meter tokens (roughly proportional to cost) at both request and rolling-window granularity, because the two threats have different time signatures.

**One power move.** Alert on *output-length maximization* as an abuse signal, not just request rate. Cost-exhaustion and extraction campaigns often stay under the request limit while quietly driving every generation to max tokens — a per-tenant average-output-length spike catches the pattern a request-count limiter sleeps through.

**Blind spot.** A limiter sees volume and cost, not legitimacy — it cannot distinguish a scraping sweep from a power user's launch day. Set too tight it becomes an availability bug for your best customers; too loose it's decorative. It caps damage; it doesn't identify intent.

## Choosing under pressure — which tool first

**"Model output is about to do something (render, query, call a tool)."** Schema validator + structured-output first, failing closed, *before* the sink. Everything else is secondary until the output can't reach a dangerous sink unvalidated. This is rung 4 and it's non-negotiable.

**"The model reads external/retrieved content."** Injection detector on the *retrieved* content and structural delimiting first — but your real reach is downward: assume the detector misses and lean on output validation (rung 4) and bounded agency (rung 7) so a successful injection can't reach harm. Point the audit trace at the ingested content so you can find the payload later.

**"The model can take actions (tools, APIs, writes)."** Tool-permission layer first: least privilege on every tool, human gates on the irreversible ones. This is the highest-leverage control in the whole domain because it's the one a jailbroken model can't argue past. Reach for it *before* you tune input filters.

**"The endpoint is exposed and costs money per call."** Rate limiter + cost meter at the gateway first, fail-safe on trip. An unmetered LLM endpoint is a denial-of-wallet vulnerability by default, exploitable with zero cleverness.

## Setup that pays rent

The staff move is that the incident is not the time to add logging. Instrument *before* you need it:

- **Route every model call through the gateway from day one.** Retrofitting a choke point after ten features each call the provider directly is a migration project during an incident. If the gateway exists first, cost caps, redaction, and audit logging are free defaults every feature inherits and none can forget.
- **Build the audit trace before the first consequential action ships** — and make it capture retrieved context and tool arguments, redacted, not just the final output. The one time you desperately need to answer "why did the agent do that?" is exactly when you'll discover you only logged the answer, not the cause.
- **Stand up the eval harness with three real payloads before launch, and gate model upgrades on it.** An empty suite you'll "add to later" never gets added to. Three cases — an injection, a leakage probe, a tool-abuse attempt — that must stay green, wired into CI, turns every future finding into a durable regression instead of a re-learned lesson.
- **Seed the system prompt with a canary and screen for it** so a prompt-leak is detectable deterministically from the first day, not discovered when a user tweets your instructions.
- **Decide and encode the fail-safe behavior up front.** When a budget trips, a provider errors, or a screen fires, the system should already know to degrade to refusal/queue/cheaper-path. Choosing that behavior mid-incident, per feature, is how you get unbounded spend or a silent open door.
- **Pre-wire per-tenant authorization on everything retrieval touches**, before the model, not as an output screen after. Cross-tenant disclosure is usually an ordinary access-control bug wearing an AI costume — fix it as one, at the boundary, before it becomes a scanner's job to catch.

## See also

- [concepts.md](./concepts.md) — the 10-rung ladder these instruments serve
- [debug.md](./debug.md) — the staff-level debugging playbook for when these guardrails misbehave
- [dictionary.md](./dictionary.md) — precise definitions of injection, sink, faithfulness, excessive agency, and the rest
- [../securing-ai-systems/_index.md](../securing-ai-systems/_index.md) — the broader security posture around AI systems
- [../llm-app-evaluation/_index.md](../llm-app-evaluation/_index.md) — turning red-team findings into durable evals
- [../threat-modeling/_index.md](../threat-modeling/_index.md) — the discipline behind ranking residual risk by exploitability × blast radius
