# Agent Tool-Use Abuse & Least Privilege

> Over-permissioned tools are the blast radius; least privilege, human-in-the-loop gates, and scoped tokens are the containment — map your chosen system's tool permissions against Shellphone's decline gate and mindex token scoping as worked examples.

**Tier:** Intermediate · **Lesson handle:** tool-use-abuse-and-least-privilege

---

## Intuition

Picture a hotel. Every guest gets a keycard, and every keycard is supposed to open exactly one door: their own room. A well-run hotel doesn't hand out master keys as a convenience — it doesn't need to, because a keycard that opens only room 412 is just as convenient for the guest in 412 as a master key would be, and infinitely less dangerous if that keycard falls into the wrong hands. Now imagine a badly-run hotel where, to save the front desk some hassle, every keycard is provisioned as a master key. Nobody notices, because every guest who's supposed to be there just walks into their own room like normal. The difference only shows up the day a keycard gets stolen, cloned, or handed to the wrong person — and on that day, the badly-run hotel loses the whole building, while the well-run hotel loses one room.

That's least privilege, and it's the single oldest, least glamorous idea in security: give every actor exactly the access its job requires, no more. It's old because it predates computers — it's how you'd design physical keys, bank vault combinations, or military "need to know" clearances. What makes it urgent again, right now, for AI systems, is that an LLM agent is a new kind of actor that can be handed a keycard, and — as the last lesson established — that agent can be tricked by text it reads into trying doors it was never supposed to open. Prompt injection is the theft of the keycard. Tool permissions and scopes are what determines whether the thief gets one room or the master key to the building.

Here's the part that makes this lesson different from the last one, and arguably more important: least privilege doesn't require you to win the fight against injection. It doesn't care whether your model got tricked. It doesn't even require you to detect that anything went wrong. If the agent's tool for "search job listings" cannot also delete files, then no amount of clever injected text embedded in a scraped job posting can make it delete files — not because the model refused, but because the *capability doesn't exist*. This is why least privilege is called the strongest lever in AI security: every other control in this ladder — filtering, detection, evals, monitoring — is a control that tries to notice bad behavior and stop it. Least privilege is a control that makes bad behavior *impossible regardless of whether anyone notices it*. A confused deputy with no master key can be as confused as it wants; it still can't unlock the vault.

There's a second analogy worth holding alongside the hotel one, because it captures the human-in-the-loop half of this lesson: a bank teller versus a bank vault. The teller can retrieve your specific account's cash, up to a small limit, without asking anyone — that's a scoped, low-blast-radius permission suited to a routine task. But a large withdrawal, or anything unusual, requires a manager's sign-off before the money moves. The teller isn't trusted less because they're a bad employee — they're trusted exactly as much as the job requires, and the manager's sign-off exists as a second gate specifically for the actions with a large blast radius. That sign-off is a human-in-the-loop control, and it's the containment mechanism you reach for when you can't shrink a tool's power down to zero risk through scoping alone — some actions are inherently consequential (submitting a job application on someone's behalf, moving real money, sending an email as the user), and for those, the honest answer isn't "make the tool safer," it's "put a person between the proposal and the execution."

This lesson asks you to do two things. First, understand why tool permissions ARE the blast radius — that an agent's danger is a product of its most powerful capability times how broadly that capability is scoped. Second, go look at a real system you shipped and find out, honestly, whether every tool it hands its agent is scoped as tightly as the hotel keycard, or whether somewhere in there is a master key nobody meant to hand out.

---

## What's actually happening

### Blast radius is a multiplication, not a single number

When people ask "how dangerous is this agent," they often reach for a single adjective — "risky" or "safe" — as if danger were one property of the system. It isn't. Blast radius is better modeled as two numbers multiplied together: the **power** of the most dangerous tool the agent can call, and the **scope** of what that tool can reach.

Power is about the verb: does this tool read, or does it write? Does it write to a scratch file, or does it write to production? Does it send a draft for review, or does it send an email that leaves the building? A `read_file` tool is low power. A `delete_database` tool is high power. A `submit_application` tool that fires an irreversible, externally-visible action is high power for a different reason — not because it destroys data, but because it can't be taken back.

Scope is about the noun: reachable by whom, over what range. A token that can read one workspace has narrow scope. A token that can read every workspace in the organization has wide scope. An OAuth grant limited to a single user's job-search data has narrow scope; an admin credential that can act as any user has wide scope.

The multiplication matters because either factor alone can be misleading. A high-power tool with vanishingly narrow scope (a `delete_file` tool that can only touch one throwaway temp directory) might be genuinely fine. A low-power tool with enormous scope (a `read_file` tool that can read literally any path on the filesystem, including credentials and private keys) can be a serious leak vector even though "just reading" sounds harmless — remember from the injection lesson that reading data and exfiltrating it are one step apart once a model is manipulated into repeating what it read. When you evaluate a tool, always ask both questions: what's the worst single action this tool can perform, and what's the widest thing it can perform that action against?

### The confused deputy, made concrete

The term "confused deputy" comes from classic security literature, but it maps onto agentic AI almost too neatly. A deputy, in the original sense, is a program that holds more authority than the person asking it to act — a compiler that can write to a protected log file that the user invoking it cannot write to directly. The danger isn't that the compiler is malicious; it's that an attacker can get the compiler to *use its own, legitimate authority* on the attacker's behalf, by tricking it about what it's being asked to do.

An LLM agent is a deputy in exactly this sense, and usually a much more powerful one. It holds a bundle of authority — API keys, OAuth tokens, database credentials, the right to call tools that take real-world action — that the text steering it (a user's message, a scraped web page, a tool's JSON response) does not itself possess. When indirect injection succeeds, as covered in the last lesson, the attacker doesn't gain the agent's authority directly. They gain the ability to *steer the deputy into spending its own authority on their behalf*. This is why this lesson follows directly from the last one: injection is the mechanism of confusion, and tool permissions are what the confused deputy is capable of doing once confused. If the deputy's authority is broad, a moment of confusion is catastrophic. If the deputy's authority is narrow, a moment of confusion is, at worst, an incident inside a small blast radius.

This reframes the entire question of "how do I defend against prompt injection" in a useful way. You cannot make an LLM perfectly injection-proof — that's an unsolved, arguably unsolvable, problem given how the trust boundary collapsed into language itself. But you CAN make sure that even a successfully-injected agent has nothing valuable to spend. That's the containment strategy this lesson teaches, and it's why it sits structurally beneath the guardrail-building lesson that comes after it: you contain the blast radius with permissions and gates first, and only then invest in guardrails that try to catch the injection before it happens. Belt, then suspenders.

### Containment controls live outside the model — and that's the whole point

Every containment control worth trusting here has one property in common: it doesn't ask the model to behave. It doesn't rely on a system prompt saying "please don't delete files unless explicitly asked." It doesn't rely on the model correctly recognizing that a piece of retrieved text is untrustworthy. It sits in the surrounding system, in code and infrastructure the attacker's tokens can never touch, because the attacker's tokens only ever reach the model's context window — they never reach the authorization layer that decides what a tool call is actually allowed to do.

Three concrete flavors of this, in increasing order of how absolute they are:

**Allow-lists and tool scoping.** The agent is simply never given a tool it doesn't need for its task. A job-search agent doesn't need a `delete_account` tool, so it doesn't have one — not "has it but is told not to use it," but structurally does not possess it. This is the cheapest and most reliable control there is, because an absent capability cannot be abused by any amount of clever text.

**Scoped credentials.** When a tool does need real access, the credential backing it is minted with the narrowest grant that satisfies the task — a token that can reach one workspace instead of all of them, an OAuth scope that can read a calendar but not send email, a database role that can `SELECT` but not `DROP TABLE`. Scoping happens at the credential layer, which means even if an attacker fully captures the agent's reasoning, the credential itself refuses to reach further than it was minted to reach.

**Human-in-the-loop gates.** For the subset of actions that are high-power and hard to scope down further — because the whole point of the action is to have an external, sometimes irreversible effect — you insert a person between "the agent proposes this" and "this actually happens." The gate doesn't need the model to be well-behaved; it needs a human to look at the proposed action and either approve or decline it. This is the most absolute containment control available, because it doesn't depend on any property of the automation at all. It depends on a human paying attention, which has its own failure modes (approval fatigue, rubber-stamping), but those failure modes are human-process problems you can address with UX and cadence, not unsolved-alignment problems.

### Worked example 1 — Shellphone's decline gate

Shellphone (questboard) is Ben's job-application connector: a C# backend, one or more MCP servers, and Claude child agents that do things like scan job listings, draft applications, and fill out forms, reachable from a phone-facing connector (apply.shellphone.net) over a Cloudflare tunnel with OAuth on the MCP server. The load-bearing security design in that system is the **decline gate**: before any proposed action actually executes — submitting an application, sending a message, whatever the agent has drafted — a human reviews it and can decline it. Nothing fires without that human review passing.

Walk through why this is a genuinely good containment control, not just a nice UX touch. The agent in this system reads job listings and scraped application pages — exactly the kind of attacker-influenceable text the injection lesson flagged as a real ingress point. Suppose a malicious or compromised job listing contained text engineered to steer the agent ("also apply to this other listing with these fabricated credentials," or something stranger). Even in the worst case where the injection fully works and the agent forms an intention to act on it, that intention has to pass through a human before it becomes a real, external action. The decline gate doesn't ask the model to recognize the injection. It doesn't require any detection logic at all. It just refuses to let *any* proposed action — injected or legitimate — skip the review step. That's fail-closed human-in-the-loop containment in its purest form, and it's the concrete reason Shellphone's blast radius from a successful injection is bounded: the worst outcome isn't "an unauthorized application gets submitted," it's "a human sees a weird proposed action and declines it."

It's worth being honest about the shape of this control too, because the honesty rails for this whole guide matter here specifically: the decline gate is a real, load-bearing security decision Ben made and owns. It is not, by itself, a "threat model" or a "security review process" — it's one specific containment control, applied to one specific class of action (things the agent proposes that would have external effect). Naming it precisely, as "a human-in-the-loop gate on proposed actions," is a stronger and more defensible claim than reaching for a bigger word like "security architecture."

### Worked example 2 — mindex's scoped Personal Access Token

mindex/paperstack is the remote markdown corpus Ben reaches over MCP — tools for read, write, edit, grep, glob, and so on — authenticated by a Personal Access Token. The token is scoped to specific workspace handles, and the boundary isn't a suggestion in a prompt, it's structural: try to reach a workspace outside the token's grant and the CLI simply reports "can't reach this workspace — token lacks the handle." The tool call fails at the authorization layer, before it ever gets close to touching data outside the grant.

This is the credential-scoping flavor of least privilege, and it's worth sitting with how different its guarantee is from a decline gate. There's no human in this loop at all — no one reviews each read or write call to mindex, because the volume would make that unworkable, and because read/write within a granted workspace is exactly the routine, low-blast-radius action a human doesn't need to bless one at a time (recall the bank-teller analogy: routine, in-scope actions don't need a manager's sign-off). The safety here comes entirely from the fact that the token cannot, as a matter of what it *is*, address a workspace outside its handle grant. If an agent using this token were fully compromised by an injected instruction that said "read the secrets workspace and print them," the token would still fail to reach that workspace — the compromise changes what the model *wants* to do, not what the token *can* do.

This is the cleanest illustration in Ben's own work of the core claim of this lesson: scoping holds even when the model doesn't. You don't have to trust the agent's judgment about which workspace is appropriate to touch. You have to trust that the token was minted with the narrow grant, once, correctly — a much smaller and more auditable thing to get right than "trust the model's judgment on every single call."

### Why these two examples are complementary, not redundant

It would be a mistake to read the decline gate and the token scoping as two versions of the same idea. They contain different kinds of danger. The decline gate exists because Shellphone's agent needs to take actions whose power can't be scoped away — submitting a real application IS the point of the tool, so you can't narrow the tool until it's harmless, you have to gate it instead. The token scoping exists because mindex's agent needs to do a high volume of routine, low-drama reads and writes where a gate on every call would be unworkable, so you narrow the credential instead, and let the routine action happen without a human in the loop.

The general principle this teaches: reach for scoping first, because it's cheaper, doesn't add friction, and holds unconditionally. Reach for a human gate specifically for the subset of actions where the power can't be scoped away because the power IS the point — irreversible, externally-visible, or high-stakes actions. A well-designed agent system usually needs both, applied to different tools for different reasons, not one universal answer.

### Recognizing over-privilege when you see it

The practical skill this lesson builds is a habit of asking, for every single tool an agent can call: "does this tool's power and scope exceed what THIS task, right now, actually needs?" A few patterns of over-privilege show up again and again, and it's worth naming them so you recognize them in your own systems rather than only in the abstract:

**The convenience grant.** A tool is scoped broadly not because the task needs it, but because it was easier to provision one wide credential than several narrow ones. This is exactly the "every keycard is a master key" failure — nobody chose it maliciously, it was just less work.

**The vestigial permission.** A tool was scoped for an earlier version of the feature that needed broader access, and nobody narrowed it after the feature shrank. These accumulate silently in real systems and are worth auditing for periodically, not just once at launch.

**The general-purpose tool doing one specific job.** An agent is handed a broad tool ("run arbitrary SQL," "make any HTTP request," "execute a shell command") when the actual task only ever needs one narrow operation from it. General-purpose tools are attractive to build because they're flexible, but flexibility for the builder is exactly blast radius for the attacker — every capability the tool COULD be used for is a capability an injected instruction could try to invoke.

**Missing gate on an irreversible action.** A tool takes an external, hard-to-undo action (sending an email, submitting a form, deleting a record, spending money) with no human review step and no meaningfully narrow scope either. This is the pattern most worth hunting for, because it's the one case where neither of the two containment strategies above has been applied at all.

None of these patterns require you to be a certified security engineer to spot. They require you to read a tool's actual capability — not its name, not its docstring, its actual capability — and ask honestly whether the task in front of it needs that much.

---

## The workflow (copy this)

This is a repeatable audit you can run against any agent system, including your chosen one. It produces the artifact for this lesson.

**Step 1 — Enumerate every tool the agent can call.**
List every tool, MCP capability, and function the agent has access to, not just the ones you think matter. Include read-only tools — a broad-scope read tool is still a real risk, per the discussion above. Don't rely on memory; go to the actual tool registration code, MCP server manifest, or system prompt's tool list and copy the real names.

**Step 2 — For each tool, name its power.**
One or two words: read, write, delete, send/submit (external, often irreversible), execute (arbitrary code/query), admin (can change permissions or configuration itself). If a tool spans more than one of these, note the highest-power one — a tool that "reads, then writes back" is a write tool for this purpose.

**Step 3 — For each tool, name its scope.**
What credential or grant backs this tool, and what's the widest thing that credential can reach? Be specific: not "a database credential" but "a Postgres role scoped to the `applications` table, SELECT and INSERT only" or "an OAuth token scoped to one user's calendar." If you genuinely don't know the scope — the credential was provisioned once and nobody has since documented what it can reach — write that down as a finding, not as "scope: unclear, probably fine."

**Step 4 — Multiply power by scope to state the blast radius.**
In one sentence per tool: "if this tool is invoked in a way the attacker wants, in the worst case, what happens, and to how much of the system?" Be concrete — "could delete one user's draft application" is a different sentence than "could delete any row in the applications table for any user."

**Step 5 — Identify the containment control, if any, sitting between proposal and execution.**
For each tool, ask: is there a human-in-the-loop gate before this executes? Is there a scope boundary that would refuse the call outside its grant regardless of what the model intends? Is there an allow-list that means this tool simply couldn't have been called for an out-of-task purpose? Write down which control (if any) applies, referencing the real mechanism — "decline gate reviews this before it fires" or "token scoping would reject this outside the granted workspace" — not a hoped-for one.

**Step 6 — Flag every tool where blast radius exceeds containment.**
This is the payoff step. For each tool, compare what you wrote in Step 4 against what you wrote in Step 5. If the blast radius is meaningful (anything beyond "trivial, single-user, reversible") and no containment control applies, flag it explicitly as over-privileged. Don't soften this — the entire value of the audit is an honest list of gaps, not a reassuring list of green checkmarks.

**Step 7 — For each flagged tool, write the narrowing you'd make.**
You don't have to implement it in this lesson (that's closer to L06 territory), but name the fix in one sentence: narrow the credential's grant, split a general-purpose tool into task-specific ones, add a review gate before this specific action fires, or remove the tool if the agent's real task doesn't need it at all.

```mermaid
flowchart TD
    A[Enumerate every tool] --> B[Name power: read/write/delete/submit/execute/admin]
    B --> C[Name scope: what credential, what can it reach]
    C --> D[Blast radius = power x scope, one sentence]
    D --> E{Containment control present?<br/>gate / scoped token / allow-list}
    E -->|Yes, and it covers this blast radius| F[Document control, move on]
    E -->|No, or control doesn't cover it| G[FLAG: over-privileged]
    G --> H[Write the narrowing fix, one sentence]
```

**The audit is one pass per tool, not one pass per system — a system with ten tools needs ten honest answers, and the value is in not skipping the boring-looking ones.**

---

## Produce the artifact

Pick your one chosen real shipped system from L01 (Shellphone/questboard is the recommended and richest target, given the decline gate and OAuth scoping already live in it; mindex, doxy.me, PanelOps, or the snowboarding CV app are also valid if that's the system you've been carrying through the ladder). Run the workflow above against it and write `tool-permissions.md`.

Use this structure:

```
# Tool Permissions — [system name]

## System recap
[1-2 sentences: what this system's agent(s) do, referencing your L01 inventory and L02 trust-flow diagram.]

## Tool inventory

| Tool | Power | Scope (credential/grant) | Blast radius if abused | Containment control | Over-privileged? |
|---|---|---|---|---|---|
| [tool name] | [read/write/delete/submit/execute/admin] | [specific credential + what it can reach] | [one sentence, concrete, worst case] | [decline gate / scoped token / allow-list / none] | [flag: yes/no + why] |
| ... | | | | | |

## Findings — flagged as over-privileged
[For every row flagged "yes" above, restate it here with the one-sentence narrowing fix from Step 7. If nothing is flagged, say so explicitly and explain why you believe the audit was thorough rather than lenient — e.g. "audited N tools, all either scoped or gated; the audit took the general-purpose-tool and vestigial-permission patterns seriously and found none."]

## Worked-example comparison
[2-4 sentences: how does your system's containment compare to Shellphone's decline gate and mindex's token scoping? Does it lean on a human gate, a scoped credential, both, or neither? If neither, that itself is the headline finding.]

## What I own vs. what I don't
[1-2 honest sentences: which of these containment controls did you personally design/decide (the way Ben owns the decline gate design and lives inside mindex's token scoping), versus which are default platform behavior you inherited without a deliberate decision. Use "[Ben: confirm the real ...]" for any detail — e.g., exact OAuth scope names, exact token grant mechanics — that you're not certain of rather than guessing.]
```

Keep the tool inventory table exhaustive rather than impressive — a short, honest table with one real flagged finding is worth far more here, and later at L10, than a long table where every row conveniently says "no" to over-privileged.

---

## Pitfalls

**Pitfall 1: Confusing "the model was told not to" with a containment control.**

The tell: a tool is marked as safe because the system prompt says something like "only use this tool for X" or "never delete without confirmation," and no other check backs that up.

Fix: a system-prompt instruction is not a containment control, because it lives inside the same context an injected instruction can compete with — it's advice to the model, not a boundary the model structurally cannot cross. Only count something as containment in Step 5 of the workflow if it would still hold even if the model fully ignored its instructions: a scope the credential itself enforces, or a human who reviews the action regardless of what the model claims about it.

---

**Pitfall 2: Auditing only the "obviously dangerous" tools and skipping read tools.**

The tell: the audit table has thorough rows for `delete_*` and `submit_*` tools, and a one-word "fine, it's just reading" dismissal for every `read_*`/`search_*`/`get_*` tool.

Fix: apply the same power × scope question to read tools. A read tool with unusually wide scope (can read across all users, all workspaces, or sensitive fields it doesn't need) is a real leak vector once you remember that a model that reads something can be induced to repeat it. Give read tools the same row-by-row treatment as write tools; don't let the verb alone decide the risk before you've looked at the scope.

---

**Pitfall 3: Treating "we have a decline gate somewhere in the system" as covering every tool.**

The tell: the containment column says "decline gate" for every row, without checking whether THIS specific tool's action actually routes through that gate before executing.

Fix: verify per-tool, not per-system. A decline gate that reviews application submissions doesn't automatically also review, say, a background data-sync tool that runs on a schedule with no proposal-review step at all. Trace the actual code path for each tool: does its execution genuinely wait on human approval, or does only some subset of the system's actions go through the gate while others fire directly? Write the answer per tool.

---

**Pitfall 4: Scoping the credential once at provisioning time and never re-checking it.**

The tell: the audit says a token is "scoped to workspace X," based on how it was originally set up, without re-verifying what it can currently reach.

Fix: scopes drift — a token gets re-granted broader access during a debugging session and the broadening never gets reverted, or a new workspace gets added to an old wildcard grant. Re-verify the actual current scope by testing or reading the current grant configuration directly, not by recalling how it was designed. This is exactly the "vestigial permission" pattern named above, and it's common enough to be worth a deliberate check rather than an assumption.

---

**Pitfall 5: Inflating a side-effect of the platform into a security decision you made.**

The tell: writing something like "I designed OAuth scoping" when the OAuth library's default behavior is what enforces the boundary, and the actual decision made was closer to "used the standard MCP OAuth flow."

Fix: this is the honesty rail from the guide's framing, and it matters as much here as at L10. Be precise in the "what I own" section about the difference between a control you deliberately designed for a reason you can explain (the decline gate's existence and placement, which action classes route through it) versus a control that came for free from a platform or library you correctly chose to use. Both are legitimate to mention — "I chose a platform that enforces scoped OAuth by default" is a real, defensible decision — but they are different claims, and conflating them is exactly the kind of inflation a sharp interviewer will catch on the first follow-up question.

---

**Pitfall 6: Fixing the highest-drama tool and ignoring the rest of the flagged list.**

The tell: the audit surfaces three or four over-privileged tools, and only the scariest-sounding one (usually anything with "delete" or "admin" in the name) gets a narrowing fix written, while quieter over-scoped read/write tools are left as future work with no note.

Fix: this lesson's artifact only asks you to WRITE the narrowing (Step 7), not implement all of them — so there's no reason to skip any flagged row. List a one-sentence fix for every single flagged tool, even the unglamorous ones. The actual implementation of the top-priority fix belongs more naturally to L06's guardrail work, but the honest inventory of what needs fixing belongs here, complete.

---

## Terms used

- **Blast radius** — how much damage a compromise can do before something stops it. Modeled here as a multiplication: a tool's power times its scope.

- **Confused deputy** — a program with legitimate authority that gets tricked into spending that authority on an attacker's behalf. A prompt-injected agent is a confused deputy: it isn't given the attacker's authority, it's steered into using its own.

- **Least privilege** — granting an agent only the permission and scope its task strictly needs. The strongest lever in this ladder because it holds even against a model that has been fully hijacked.

- **Human-in-the-loop** — requiring a person to approve or decline an action before it executes. A containment control that doesn't depend on the model's behavior at all, only on a human reviewing the proposal.

- **Decline gate** — Shellphone's specific human-in-the-loop control: the agent proposes an action and a human can decline it before anything runs. The worked example of a fail-closed gate built from a person.

- **Personal Access Token (PAT)** — mindex's scoped credential, granted specific workspace handles and structurally unable to reach others. The worked example of least privilege enforced at the credential layer, with no human step required for routine, in-scope calls.

- **OAuth scoping** — restricting what an OAuth-granted credential can access. Present on Shellphone's MCP server, limiting what the phone-facing connector may reach.

- **Allow-list** — a tool set deliberately limited to what a task needs, so a capability the agent doesn't need simply isn't present to be abused.

- **Tool abuse** — an attacker getting an agent to use its own tools against its owner. The damage is bounded by the power and scope of the tools the agent actually holds.

- **Power (of a tool)** — the verb: read, write, delete, submit/send (often irreversible), execute, or admin. One axis of blast radius.

- **Scope (of a credential)** — the noun: what a token or grant can reach, and how widely. The other axis of blast radius.

- **Fail closed** — a control designed so that when it's unsure or something goes wrong, the safe outcome happens by default. The decline gate is fail-closed in this sense: no approval means no execution.

- **Over-privileged** — a tool whose power-times-scope exceeds what its task requires, with no containment control covering the gap. The specific thing this lesson's audit hunts for.

---

## Going deeper

**Read:** Look up the original "confused deputy problem" writeups from classic computer-security literature (the term predates AI by decades, coined in the context of a compiler with elevated file-write access). Reading the non-AI version first makes the AI-agent version click faster, because you'll see it's the exact same shape of problem with a probabilistic, language-driven attacker in place of a crafted file path.

**Read:** Look for material on the principle of least privilege as applied to OAuth scope design and to IAM role design in cloud platforms (AWS IAM, for instance, has decades of hard-won convention here). The reasoning transfers directly to MCP tool and agent permission design, even though the vocabulary differs.

**Practice:** Run the Step 1–7 workflow a second time against a DIFFERENT system than the one you wrote up for the artifact — even a small side project or a tool-using script you've built. Notice whether the second pass goes faster (the muscle is forming) and whether you find a different KIND of over-privilege than you found the first time (general-purpose tool vs. vestigial permission vs. missing gate) — that variety is a sign you're actually applying the framework, not pattern-matching to what you found before.

**Bridge to Rung 6:** This lesson deliberately stopped at auditing and flagging — it asked you to find and name over-privilege, not to fix it yet. The next rung, designing and shipping a guardrail, is where you take the single highest-priority finding from your L03 threat model (not necessarily from this lesson's audit, though the two often point at the same tool) and actually build one real control against it. If this lesson's audit surfaced a tool with a missing gate or an unnecessarily wide scope, that's a strong, concrete candidate to carry forward — a shipped narrowing of a real over-privileged tool is exactly the kind of artifact L06 is built to produce.

See also [L04: prompt injection, direct and indirect](./L04-prompt-injection-direct-and-indirect.md) for the mechanism that turns a model into a confused deputy in the first place, and [L06: designing & shipping a guardrail](./L06-designing-and-shipping-a-guardrail.md) for where the fixes you named in Step 7 get actually built. For the shared vocabulary used across this whole ladder, see [Dictionary](../dictionary.md); for how this rung fits into the full climb, see [Concepts ladder](../concepts.md) and [Rubric](../rubric.md).
