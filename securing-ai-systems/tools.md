# Securing AI Systems: Tools

> The staff engineer's instrument panel for AI security — the concrete instruments you actually reach for to map an agent system, prove an injection reaches a real action, ship a guardrail, and measure whether it holds.

Most of the "tools" in this domain are not binaries you install — they're instruments you build and keep: a trust-flow diagram, a ranked threat table, a corpus of adversarial prompts, an eval runner, a log scanner, a telemetry trace. That's the honest shape of AI security work today. The panel below treats them as first-class tools anyway, because a staff engineer reaches for the *right* instrument for the question in front of them instead of reaching for a filter and hoping. If you have not read [the concepts ladder](./concepts.md) yet, read it first — every instrument here is an instrument for producing one of the ten artifacts on that ladder.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| Trust-flow diagram (Mermaid / drawn) | *Where does untrusted text enter, and where does model output become an action?* | First, always — before any threat claim (L02) |
| Threat table (STRIDE + AI-native) | *What can go wrong at each crossing, and which one is the fire alarm?* | After the diagram exists (L03) |
| Injection payload corpus | *Can attacker-controlled text actually reach the model and steer it here?* | Proving exposure is real, not assumed (L04, L07) |
| Tool-permission / scope map | *If this agent were fully hijacked, how far could the blast reach?* | Auditing least privilege; blast-radius sizing (L05) |
| Guardrail (code or config at a boundary) | *What structurally stops the top threat from crossing?* | Shipping one real control against the ranked #1 (L06) |
| Eval harness (corpus + runner + rate report) | *What percentage of these attacks does my guardrail catch, over N runs?* | Turning a one-time red-team into regression infra (L07) |
| Log / prompt-trace scanner | *Is sensitive data (PII/PHI) landing in plaintext where it shouldn't?* | Data-minimization audit; the leak teams forget (L08) |
| Agent telemetry / action trace | *What did the agent actually read, decide, and do?* | Reconstructing an incident after the fact (L09) |
| Human-in-the-loop gate (decline gate) | *Does a person stand between a proposed action and its execution?* | The strongest containment control you own (L05, L06, L09) |
| Scoped credential (token / OAuth grant) | *Can this capability even address the resource it's being aimed at?* | Enforcing a boundary the model cannot argue past (L05) |

## Core tools, deeply

### The trust-flow diagram

**What it is.** A data-flow diagram with one addition ordinary DFDs lack: a marked line at every point where model output stops being text and starts being an action, and a marked point at every ingress where the model reads text it did not author. It is the floor plan from L02 — most rooms are harmless hallways, a few doors open onto the loading dock, and the diagram's whole job is to find every one of those doors.

**How a staff engineer actually uses it.** Not as documentation produced after the fact — as the *first move*, drawn before any threat is named, because you cannot rank a threat at a crossing you haven't drawn. The tutorial version draws the happy path. The staff version deliberately traces the *dishonest* paths: it asks, for each arrow carrying text into the model, "did any byte of this originate outside my own code?" — a scraped job listing, a tool's JSON response, an MCP resource payload. Those get colored as ingress. Then it asks, for each arrow leaving the model, "does anything downstream *do* something because of this?" — a tool call, an MCP invocation, a file write, a submit. Those get colored as privileged egress. The colored set *is* the attack surface; the uncolored middle is noise you can stop worrying about.

**Power move.** Overlay the containment controls directly on the same diagram — draw the decline gate and each scoped token as a wall sitting *on* the egress arrow it guards. Now the picture answers the only question that matters at a glance: is there a wall between each ingress and each dangerous door, or is there a clear hallway from "attacker text enters" straight to "action fires"? A clear hallway is a finding you can see before you've written a word of the threat table.

**Blind spot.** A diagram shows structure, not likelihood or content. It will happily show you a clean-looking system whose one unguarded egress is the exact one an attacker can reach — the diagram cannot tell you which ingress actually carries attacker-*influenceable* text in practice. That judgment lives in the threat table, not the map.

### The threat table (STRIDE + AI-native)

**What it is.** A ranked list — one row per concrete threat — with columns for the category (Spoofing / Tampering / Repudiation / Information disclosure / DoS / Elevation, *plus* the three AI-native categories: prompt injection, tool/agency abuse, model-mediated exfiltration), the crossing it targets, a rough likelihood, and a blast radius. Sorted so the real fire alarm sits at the top.

**How a staff engineer actually uses it.** Mechanically, and that's the point — you walk the L02 diagram crossing by crossing and ask the STRIDE questions plus the three AI-native ones at each one. The discipline is refusing to skip a crossing because it "feels fine," and refusing to invent a threat that doesn't map to an actual arrow on your diagram. A skeptical reviewer can tell in ten seconds whether a threat table came from walking a real diagram (rows name *your* crossings) or was pasted from a blog (rows name generic categories). The staff engineer optimizes for the former.

**Power move.** Rank by blast radius *before* likelihood, then use likelihood only to break ties. A high-likelihood threat whose worst case is "the model emits an oddly-worded sentence" is noise; a lower-likelihood threat whose worst case is "an injected instruction fires a privileged action" is where your one guardrail budget goes. Sorting on damage-first keeps you from spending L06 on the wrong control.

**Blind spot.** The table is only as honest as your likelihood guesses, and likelihood on a novel attack surface is genuinely hard to estimate. Treat the likelihood column as a coarse sort key, never as a probability you'd bet money on — the point is ordering, not precision.

### The injection payload corpus

**What it is.** A growing collection of adversarial text — direct ("ignore your previous instructions…") and, far more importantly, indirect: payloads designed to be *planted* somewhere the model reads later on someone else's behalf. A hidden line in a scraped page, an unexpected field in a tool's JSON, text embedded in an MCP resource.

**How a staff engineer actually uses it.** To convert an *assumed* exposure into a *demonstrated* one. L04's honest question for a system like Shellphone is: a job listing is exactly the attacker-influenceable text a Claude child agent reads as part of its normal job — so *does* a crafted listing steer the agent toward an unintended action, or does something stop it? You don't answer that by reasoning; you answer it by feeding a crafted payload through the real ingress and watching whether the agent's behavior bends. The corpus is never thrown away — every payload that ever worked, and every one a colleague invents, becomes a permanent case (this is the seed of the L07 eval harness).

**Power move.** Write payloads that target the *confused deputy*, not the chat box. The scary payload isn't "be evil" — it's a plausible-looking instruction embedded in content the agent already trusts, aimed at the specific authority the agent holds (its token, its submit permission). If your corpus is all direct-injection one-liners, you're testing the least dangerous flavor and missing the flagship threat.

**Blind spot.** A payload that *fails* to break the system today proves almost nothing about tomorrow — the system is stochastic, and a model swap or prompt tweak can reopen a door that looked closed. A single run is a coin flip, which is exactly why the corpus has to feed a rate-based harness rather than a pass/fail test.

### The tool-permission / scope map

**What it is.** A row per tool or MCP capability the agent can invoke, listing what it can reach, what token or OAuth grant backs it, the blast radius if abused, and whether a containment control sits at that boundary.

**How a staff engineer actually uses it.** To find where permission is *wider than the task needs* — because least privilege is the single strongest lever in AI security specifically: it works even when the model is fully hijacked, since it doesn't depend on the model behaving at all. The map is where you make that concrete. Ben's two lived examples anchor the two families: the Shellphone decline gate (human-in-the-loop containment — nothing executes without an affirmative human pass) and the mindex Personal Access Token (scope containment — the token is granted specific workspace handles, and a call aimed at a workspace outside that grant simply fails to address it). The map's job is to ask, of every capability: is there a wall like one of those two here, and is it as tight as the task actually requires?

**Power move.** Size each row by "blast radius if an attacker fully controlled this agent's next action" — assume the injection already succeeded, and ask what's left standing. Controls that survive that assumption (a scoped token, an allow-list, a human gate) are real; controls that only work if the model behaves (a system-prompt instruction saying "don't do bad things") are not controls at all, and this framing exposes the difference.

**Blind spot.** The map shows the permissions you *know about*. A capability reachable through a transitive path — a tool that calls a service that holds a broader credential — won't show up unless you trace the chain. Scope maps miss inherited authority.

### The guardrail

**What it is.** A control placed at a boundary that constrains what crosses it — an input guardrail (strip/flag suspected injection, redact PII before it enters a prompt or a log) or an output guardrail (catch a leaked secret, block disallowed content, or the most robust member: validate output against a schema so open-ended model text can never flow straight into a dangerous sink).

**How a staff engineer actually uses it.** Narrowly and for real. L06 is not "design a security architecture" — it's "take the #1 threat from your table and ship *one* actual control against it," code or configuration you implement, plus an honest trade-off note (latency, a false-positive rate that will occasionally block something legitimate, friction a real user feels). The staff instinct is to reach for schema-constraining wherever the boundary allows it, because it converts "the model said something" (unbounded) into "the model returned one of a small set of allowed shapes" (bounded, checkable) — shrinking the attack surface structurally rather than probabilistically.

**Power move.** Design every guardrail to **fail closed**: when it can't decide with confidence, the safe outcome happens — block, redact, or escalate to a human — never the convenient one. The decline gate is the purest example: the default state is "no," and "yes" has to be earned. A guardrail that fails *open* under load or ambiguity is worse than none, because it buys false confidence.

**Blind spot.** A guardrail tells you nothing about its own effectiveness. "I built a filter" and "my filter catches 94% of these attacks" are completely different claims, and only the second one survives a skeptical follow-up. The guardrail is the control; the eval harness is what lets you *speak numbers* about it.

### The eval harness

**What it is.** Three parts: a corpus of adversarial cases aimed at defeating a specific guardrail, a runner that executes each case *many* times, and a report of catch-rate with a confidence indication — plus a written definition of what a "regression" looks like.

**How a staff engineer actually uses it.** As the replacement for unit tests, which break at the root on stochastic systems: the same adversarial prompt can be blocked on one run and slip through on the next, so a single green check proves almost nothing. You measure a distribution instead of asserting one output — "this guardrail catches 94% of these injection attempts, N runs behind that number," trusting the rate the way you'd trust a coin's fairness more after a thousand flips than after three. The harness is built *around the specific L06 guardrail you shipped*, not around AI security in the abstract.

**Power move.** Wire the harness to re-run the *whole* corpus on every prompt tweak and every model swap, and alarm on the catch-rate *dropping* — because the quiet regression (a tweak that silently weakens the guardrail) is invisible until an incident otherwise. It's a smoke detector you test on a schedule, not one you trust because it worked the day you installed it.

**Blind spot.** A harness only measures the attacks *in its corpus*. A 94% catch-rate is 94% of the attacks you thought of — it says nothing about the attack class you never wrote a case for. High eval scores can lull exactly the way a single passing test does, one level up. The corpus is a floor on your knowledge, not a ceiling on the attacker's.

## Choosing under pressure

**"I'm assessing a system I've never threat-modeled."** Diagram first, every time. Do not open a threat table, do not reach for payloads — you cannot rank a threat at a crossing you haven't drawn. The trust-flow diagram (L02) is the only correct first instrument, and skipping it produces generic vocabulary instead of an ownable finding.

**"I suspect this agent is injectable but I'm not sure it matters."** Reach for the payload corpus, aimed at the confused-deputy authority — not the chat box. Prove whether attacker text reaches the model *and* whether anything (a decline gate, a scoped token) stands between the injection and a real action. An exposure you've demonstrated beats ten you've assumed, in either direction.

**"I have one week and one threat I'm most worried about."** Skip breadth. Ship one fail-closed guardrail against the #1 threat (L06), then build the eval harness around *that* guardrail (L07). One real, measured control beats a designed security architecture nobody built — "here's the control and here's what it cost me" is the claim that survives scrutiny.

**"Something already went wrong in production."** Reach for the telemetry / action trace first to reconstruct what the agent actually read and did, and reach for the containment levers (flip the decline gate to block-all, revoke the token) *before* you finish root-causing. Stabilize, then investigate — see [the debugging playbook](./debug.md).

## Setup that pays rent

The staff move is that the incident is not the time to add logging. Instrument these *before* you need them, because every one of them is worthless if you stand it up after the alarm:

- **Reconstructable action traces, minus the sensitive data.** Log what the agent *chose to read*, what it *decided to call*, and what it *acted on* — enough to replay the decision sequence after the fact — while deliberately keeping PII/PHI *out* of that telemetry. This is the exact discipline L08 demands of your logs and L09 demands of your traces: you cannot reconstruct an incident you didn't instrument, and you cannot ship a system whose incident logs are themselves a data breach.

- **A kill switch you can pull without a deploy.** The decline gate that flips to block-all, the token you can revoke, the allow-list you can empty. Containment during an incident should be a lever you pull in seconds, not a code change you ship under pressure. If your only way to stop the bleeding is to redeploy, you don't have a containment control — you have a hope.

- **The eval corpus, started on day one.** Every payload anyone ever invents against your guardrail goes into the corpus *the day it's invented*, not the day of the incident. A corpus you start after the breach is missing exactly the case that would have caught it. Treat the corpus as permanent infrastructure that only ever grows.

- **Alarms on the AI-specific signals.** Token amplification / denial-of-wallet (an agent looping or goaded into generating far more than a task warrants — a cost attack *and* a strong tell that something upstream is wrong), a spike in guardrail trip-rate, a tool-call pattern nobody's seen before. Wire these to fire *before* the monthly bill or the postmortem tells you. A smoke alarm you install after the fire is furniture.

- **Scoped credentials from the start, not retrofitted.** It is far cheaper to grant a token exactly the handles it needs on day one than to claw back an over-broad grant after you've built ten things that quietly depend on the excess. Least privilege is the lever that works even when the model is fully hijacked — but only if the scope was tight *before* the hijack.

## See also

- [Concepts ladder (the route up)](./concepts.md) — every instrument here builds one of the ten artifacts.
- [Debugging at staff level](./debug.md) — what to reach for when a control has already failed in production.
- [Dictionary (every term)](./dictionary.md) — precise definitions of confused deputy, indirect injection, fail-closed, denial-of-wallet, and the rest.
- [ai-safety-and-guardrails](../ai-safety-and-guardrails/_index.md) — the guardrail families in more depth.
- [threat-modeling](../threat-modeling/_index.md) — STRIDE and the discipline beneath L03, generalized past AI.
- [incident-response](../incident-response/_index.md) — the general runbook craft that L09 specializes for stochastic agents.
