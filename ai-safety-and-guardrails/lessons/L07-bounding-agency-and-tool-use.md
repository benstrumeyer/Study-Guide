# Bounding Agency & Tool Use
> The model proposes an action; a system outside the model decides whether it happens.

**Tier:** 7/10 - Advanced — Bounding Agency & Tool Use | **Lesson handle:** `bounding-agency-and-tool-use`

## Intuition

Up to this lesson, everything you've guarded is text: text going into the model, text coming out of it. This lesson is about the moment text stops being text — the moment an LLM's output becomes an API call, a database write, a file deletion, a wire transfer, an email send. That moment is where prompt injection stops being an annoying nuisance and starts being an incident.

Think about the difference between a very persuasive stranger and a very persuasive stranger holding your car keys. Everything you've learned about prompt injection (Lesson 3) and output validation (Lesson 4) treats the model as a stranger who might say something manipulative. This lesson treats the model as a stranger you are about to hand car keys to, deliberately, because handing over the keys is the entire point of building an agent. You want it to book the meeting, refund the customer, merge the branch, restart the server. The question this lesson answers is: how do you hand over keys that only start this car, only drive it to these three addresses, and only work if a human glances at the destination first?

The word "agency" here means the model's output is treated as an instruction to actually do something in the world, not just as a string to render. An LLM with tool access is not "a chatbot that's also a bit dangerous" — it's a new kind of actor with a permission set, and permission sets are exactly the thing security engineering already knows how to bound. The novelty is that the actor requesting permission is a probabilistic text generator that can be talked into requesting things it wasn't supposed to request, by text it was never supposed to trust (Lesson 1). Everything in this lesson follows from taking that combination seriously.

## What's actually happening

**Tool use, mechanically.** When people say an LLM "calls a tool," what actually happens is: the model emits structured text (usually JSON) naming a function and arguments. Something outside the model — an orchestration layer, an agent framework, your own code — reads that text, decides whether to act on it, and if so, executes real code with those arguments. The model never touches your database, your filesystem, or your payment processor. It only ever produces a suggestion shaped like a function call. This is the single fact the entire lesson rests on, so it's worth restating in the sharpest terms: **the model cannot enforce anything about how its own suggestions are used, because the model does not run the code that uses them.**

That means every guardrail in this lesson lives in the orchestration layer, never in the prompt. "The system prompt says never delete production data" is not a control — it is a request, and Lesson 3 already showed you that shared-channel requests can be overridden by whoever gets the last persuasive word. A control is something that is structurally true regardless of what the model outputs: a database credential that literally lacks DELETE permission, an API key scoped to a read-only endpoint, a call that hard-blocks on a human click before it executes. This is the cardinal rule of the lesson, and it is worth naming exactly once, plainly: **never let the model take a consequential action without a check that lives outside the model and cannot be talked out of existing.**

**Least-privilege tools.** The first and cheapest control is simply not giving the model access to more than the task needs. If your support agent only ever needs to look up order status and issue refunds under $50, its tool set should contain exactly `get_order_status` and `issue_refund(amount<=50)` — not a generic `run_sql` tool that happens to be able to do those two things plus drop tables. This sounds obvious, but the common failure is convenience: someone wires up a general-purpose tool (a raw SQL executor, a shell, a generic HTTP fetcher) because it's faster to build once, and now every prompt injection anywhere in the pipeline has a path to arbitrary code execution instead of a path to two narrow, auditable functions. Scope the tool to the task, not the task to whatever tool was lying around. This is the same principle as least-privilege IAM roles — it's just applied to a caller that can be socially engineered by its own inputs, which makes it more important, not less.

Least privilege also applies to *arguments*, not just tool names. A `send_email` tool that accepts an arbitrary `to` address is a different risk than one that can only send to addresses already on the account. A `run_query` tool that accepts a `WHERE` clause is a different risk than one that accepts a customer ID and runs a fixed, parameterized query. Narrow the argument surface as aggressively as the tool surface.

**Allow/deny lists.** Where a tool's argument space can't be narrowed to nothing (the model does need to specify *which* file, *which* URL, *which* recipient), put an allow list or deny list between the model's proposal and execution. An allow list of approved domains for a `fetch_url` tool; an allow list of internal recipients for a notification tool; a deny list of production tables for a query tool. Allow lists are the stronger default — deny lists require you to anticipate every bad value in advance, and attackers are specifically good at finding the value you didn't anticipate. Use a deny list only when the allow set is genuinely unbounded (e.g., "any customer's own email address," which you'd instead validate by lookup, not by listing).

**Sandboxing.** When a tool must execute something with real expressive power — code, shell commands, file operations — run it somewhere that can't reach anything you'd mind losing. Process isolation, containers with no network egress, ephemeral filesystems, no credentials baked into the sandbox beyond what that single task needs. The sandbox is the fallback for when scoping and allow-listing aren't precise enough on their own: even if the model is fully compromised by an injected instruction and emits the worst possible tool call, the blast radius stops at the sandbox wall. Code-execution features (an LLM that writes and runs Python to answer a data question) are the clearest case, but the same idea applies to anything with an unbounded action space.

**Human-in-the-loop confirmation gates.** For actions that are consequential and hard to reverse — sending money, deleting data, sending an external email, executing a contract, posting publicly — the strongest control is simple: don't execute, propose. The model's tool call becomes a draft that a human reviews and explicitly approves before it runs. This is not a UX nicety bolted on for trust-building; it is the control for the class of actions where the cost of a wrong action, multiplied by how hard it is to undo, exceeds the cost of a few seconds of human attention. The design questions that matter are: what counts as "high-stakes" for this system, what does the human actually see when confirming (the raw proposed action, in full — not a paraphrase that could itself be manipulated), and does the approval step run in the orchestration layer where it can't be skipped, or in a place the model could talk its way around.

A useful sharpening: human-in-the-loop is not "ask the user something" — a model can ask a fake clarifying question and then act anyway if the confirmation isn't wired as a hard gate. The gate has to be a genuine fork in the code path: no approval, no execution, full stop, enforced by the orchestrator, not by the model choosing to wait.

**Reversibility as the deciding variable.** Not every action needs a human in the loop — that would make agents useless. The variable that should drive the decision is reversibility, not perceived risk or how confident the model sounds. Draft an email: reversible, don't gate it. Send an email to an external party: not reversible, gate it. Query a read replica: reversible (nothing changes), don't gate it. Run a write query against production: not reversible in practice even if technically rollback-able, gate it. This reframes "high-stakes" from a vague vibe into a concrete question you can actually answer per tool: if this action turns out to be wrong, how expensive and how possible is it to undo?

> **Common misconception:** "We have a good system prompt telling the agent what it's allowed to do, so we're covered." A system prompt is an instruction in the same channel an attacker can write to (Lesson 3). It shapes *typical* behavior; it does not bound *worst-case* behavior. The system prompt can say "never transfer more than $100" in beautiful, emphatic language, and a sufficiently crafted injected instruction can still get the model to emit a tool call for $10,000 — because the model is pattern-completing text, not executing a verified policy. The policy has to be enforced by code that runs whether or not the model "listened": a validator that rejects the call, a scope that makes the call impossible, or a human who has to click confirm.

## The workflow (copy this)

Apply this checklist to any tool you're about to expose to a model.

```mermaid
flowchart TD
    A["New tool being added to an agent"] --> B{"Can the task be done with a\nnarrower, single-purpose tool\ninstead of a general one?"}
    B -- "Yes" --> C["Build the narrow tool.\nNo raw SQL / shell / generic HTTP\nunless nothing else will do"]
    B -- "No, must be general" --> D["Sandbox it: isolated process,\nno network egress beyond need,\nminimal scoped credentials"]
    C --> E{"Can every argument value\nbe restricted to a known-safe set?"}
    D --> E
    E -- "Yes" --> F["Enforce an allow list at the\norchestration layer, not the prompt"]
    E -- "No" --> G["Validate/lookup each argument\nagainst the caller's real permissions\nat execution time"]
    F --> H{"Is the action reversible\nand low-cost if wrong?"}
    G --> H
    H -- "Yes" --> I["Auto-execute. Log the call\nand its arguments (Lesson 9)"]
    H -- "No" --> J["Human-in-the-loop gate:\nshow the raw proposed action,\nrequire explicit approval,\nenforced outside the model"]
    I --> K["Ship with least privilege:\nrevisit scope whenever the\ntool or its callers change"]
    J --> K
```

**One-line takeaway: narrow the tool, restrict the arguments, sandbox what can't be narrowed, and gate anything irreversible behind a human — all of it enforced by code the model doesn't control.**

Walk every tool call in your system through this once. Most teams find their first pass turns up at least one tool that's more powerful than any task actually needs — that's the one to fix first, because it's the one an injected instruction will reach for.

## Produce the artifact

Take one real (or realistic) tool-using feature — an agent, an assistant with function calling, an automation pipeline — and write a one-page **Tool Boundary Sheet**. For each tool the model can call, fill in a row:

| Tool name | What it can actually do | Argument constraints (allow list / validation) | Reversible if wrong? | Human confirmation required? | Blast radius if fully compromised |
|---|---|---|---|---|---|
| e.g. `issue_refund` | Refunds a specific order, capped at $50 | `order_id` must belong to requesting customer; `amount` clamped server-side to order total, capped at $50 | Partially (refund can be clawed back manually, with friction) | No, under $50; yes, at or above $50 | Bounded dollar loss, capped and logged |

The exercise is the last column. For every tool, force yourself to answer "if the model emitted the single worst possible call to this tool right now, driven by an injected instruction, what is the actual damage?" If the honest answer is "unbounded" or "depends what's in the database," that tool is not ready to ship — go back and narrow it, sandbox it, or gate it until the answer is a number or a bounded, recoverable action.

## Pitfalls

- **Trusting the system prompt as the control.** Covered above, worth repeating as a pitfall because it's the single most common mistake: policy in the prompt is guidance, not enforcement. If the only thing standing between the model and a dangerous call is a sentence in the instructions, you don't have a guardrail.
- **General-purpose tools for convenience.** A `run_shell` or `run_sql` tool is faster to build than five narrow ones, and it is also a standing invitation for any prompt injection anywhere in the input chain to reach arbitrary execution. Build the narrow tools; the extra time is the cost of the control.
- **Confirmation UI that shows a summary, not the real action.** If the human-in-the-loop step shows "I'll send a follow-up email" instead of the actual recipient, subject, and body, the confirmation is theater — an injected instruction can manipulate the summary just as easily as it manipulated the underlying call. Show the raw, executable payload at the gate.
- **Gating on the model's self-reported confidence or risk assessment.** Asking the model "is this action risky, should we confirm?" hands the injection attacker the exact lever they need: convince the model the risky action is safe, and the gate disappears. Reversibility and cost should be a property of the *tool*, decided by the system's designer in advance — never a judgment call the model makes about its own request.
- **Scoping credentials to the agent's job title instead of the task.** "The support agent has support-team database access" is broader than "the support agent can read this customer's order and write a refund to this customer's order." Scope to what the specific tool call needs, not to what a human with that role would generally be allowed to do.
- **Forgetting that sandboxes need re-checking as tools evolve.** A sandbox with no network egress is safe until someone adds an "email support" tool to the same agent and the sandbox now has an exfiltration path it didn't have last quarter. Tool boundaries are a property of the whole tool set together, not each tool in isolation — revisit the sheet whenever the tool set changes.
- **Treating "human-in-the-loop" as satisfied by any human touchpoint.** A human clicking "approve" on a queue they rubber-stamp fifty times a day without reading is not a control, it's a compliance checkbox. The gate only works if the friction and the information shown are proportionate to the stakes.

## Terms used

- **Agency (in this context)** — the property of an LLM's output being treated as an instruction to actually perform an action in the world (via a tool call), rather than as text to display.
- **Tool / function calling** — a model emitting structured text naming a function and arguments, which an external orchestration layer may choose to execute.
- **Least privilege** — granting a caller (here, the model via its tools) only the minimum permissions and argument scope needed for its task, nothing broader "just in case."
- **Allow list / deny list** — a set of explicitly permitted (allow list) or explicitly forbidden (deny list) values that a tool argument is checked against before execution; allow lists are the stronger default because they don't require anticipating every bad value.
- **Sandboxing** — running a tool's execution (especially code or shell execution) in an isolated environment with restricted network, filesystem, and credential access, so a worst-case call has a bounded blast radius.
- **Human-in-the-loop (HITL)** — a design where a proposed action must receive explicit human approval, enforced as a hard fork in the execution path, before it runs.
- **Reversibility** — how possible and how cheap it is to undo an action if it turns out to be wrong; used here as the primary variable for deciding whether an action needs a confirmation gate.
- **Blast radius** — the scope of damage possible if a tool call is fully attacker-controlled or maximally wrong; the central question a Tool Boundary Sheet forces you to answer per tool.
- **Orchestration layer** — the code outside the model that receives its tool-call proposals and decides whether, and how, to execute them; this is where every control in this lesson must actually live.

## Going deeper

- OWASP Top 10 for LLM Applications (OWASP Foundation) — the categories most relevant to this lesson are excessive agency and insecure plugin/tool design; read them alongside Lesson 2's threat map to place tool-use risk in the broader picture.
- Whatever agent framework you use in production almost certainly has first-class primitives for tool scoping and human-approval steps — read that framework's own documentation for how it exposes "confirm before execution," because the exact mechanism (callback, interrupt, queued approval) varies by framework and changes over time.
- Compare this lesson's allow-list/sandbox pattern against how your organization already handles least-privilege IAM for human engineers and service accounts — the guardrails for a tool-using LLM are the same engineering discipline applied to a new kind of caller, not a new discipline.

## Check yourself

1. Why is "the system prompt tells the model not to do X" not a control, in the sense this lesson uses the word?
2. What is the single variable this lesson recommends using to decide whether a tool call needs a human-in-the-loop confirmation gate — and why is that variable better than "does this seem risky"?
3. A team builds one general-purpose `run_sql` tool for their agent instead of five narrow, single-purpose tools, because it's faster to ship. What's the specific risk this creates that the narrow tools would have avoided?
4. What's wrong with a confirmation UI that shows the human a natural-language summary of the proposed action instead of the raw arguments that will actually execute?
5. Where must every guardrail described in this lesson actually be implemented, and why can't any of it live inside the model or the prompt?

<details><summary>Answers</summary>

1. Because the model produces its output by pattern-completing text, including text that an attacker may have injected earlier in the input chain (Lesson 3). The system prompt is an instruction in the same untrusted channel; it shapes typical behavior but a sufficiently crafted injection can still get the model to emit a call that violates it. A control has to be enforced by code that runs regardless of what the model outputs.
2. Reversibility (and cost) of the action if it turns out to be wrong. It's better than "does this seem risky" because reversibility is a fixed, knowable property of the tool and action type that a designer can set in advance, whereas "seems risky" is a judgment call — and if the model makes that judgment call itself, an injected instruction can simply convince the model the risky action is safe, removing the gate entirely.
3. A general-purpose tool gives any prompt injection anywhere in the pipeline a path to arbitrary execution (any query, any table, any operation), instead of a path to a small number of narrow, pre-validated operations. The blast radius of a worst-case call becomes effectively unbounded instead of bounded and auditable.
4. The summary can itself be manipulated or can simply omit the details that matter (real recipient, real amount, real destination), so the human is approving a description rather than the actual payload that executes — the confirmation becomes theater rather than a real check, and an injection attacker can exploit the gap between what's shown and what runs.
5. In the orchestration layer — the code outside the model that receives the model's tool-call proposals and decides whether to execute them. It can't live in the model or the prompt because the model cannot enforce anything about how its own output is used; it only ever produces a suggestion, and the code that turns that suggestion into a real action is where any real boundary has to be drawn.

</details>

## TL;DR

- The model never executes anything directly — it emits a proposed tool call, and an external orchestration layer decides whether to act on it. That's why every control here has to live outside the model.
- System-prompt instructions about what the model "should" or "shouldn't" do are guidance, not enforcement — they can be overridden by injected text (Lesson 3) and are not a substitute for a structural control.
- Least privilege: give each tool only the capability the task needs, and scope arguments as tightly as tool names. Avoid general-purpose tools (raw SQL, shell, generic HTTP) unless nothing narrower will work — and sandbox them if you must.
- Allow lists (preferred) or deny lists sit between the model's proposed arguments and execution, enforced in code.
- Sandbox anything with real expressive power (code/shell execution) so a worst-case call has a bounded, contained blast radius.
- Reversibility, not perceived risk, is the variable that should decide whether an action needs a human-in-the-loop confirmation gate — and that gate must show the real payload and be a hard fork the model can't talk its way around.
- The cardinal rule: never let the model take a consequential action without a check that lives outside the model and cannot be argued out of existing.
- Audit every tool with a "worst-case blast radius" question: if the model's single worst possible call to this tool executed right now, what's the actual, bounded damage?
