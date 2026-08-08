# Mapping the AI Attack Surface

> Draw the data/trust flow of your chosen system and mark every place model output can trigger a privileged action — agents, tools, RAG, MCP.

**Tier:** Beginner · **Lesson handle:** mapping-the-ai-attack-surface

## Intuition

Picture a building with a front desk, an accounts department, and a locked vault. Classic security is easy to reason about here because the building has doors, and doors have locks, and you can walk the floor plan marking which doors are locked and which aren't. Now picture a building where the receptionist reads every note slipped under the front door, every note found taped to the elevator wall, every note left in the suggestion box by a stranger — and treats all of them as if the CEO personally handed them over, complete with authority to sign checks. That receptionist is your LLM. L01 established that the model can't tell a note from ownership from a note from a stranger; they're both just "text I read." This lesson is about walking the actual floor plan of your real building — where do the notes get slipped in, and which doors can a note, once believed, cause to open?

That's the whole move of this rung: draw the building. Not the org chart, not the marketing diagram — the actual path tokens take from "text that entered the system" to "action the system performed in the world." Security people call this a data-flow diagram; you're building a specific flavor of it, a **trust-flow diagram**, because the thing you're tracking isn't just "where does data go" but "where does data cross from untrusted to trusted, and where does trusted-looking output cross into something with consequences." Two kinds of marks, two colors of highlighter, one diagram.

Here's the analogy that should stick: think of your agent system as a nuclear reactor's control room. The neutrons flying around inside the reactor core are like tokens flowing through the model's context — mostly contained, mostly harmless in isolation. What makes a reactor dangerous isn't the neutrons themselves, it's the control rods, the valves, the systems that convert "a lot of neutron activity happened" into "a physical thing moved in the real world." A prompt injection is a neutron that shouldn't be there. It's harmless right up until it reaches a control rod — a tool call, a file write, a submitted form — and gets converted into motion. Your job in this lesson isn't to count neutrons. It's to find every control rod, because that's where the danger actually lives.

A second, homelier analogy, because reactors are dramatic and most of you are not building reactors: think of your system like a restaurant kitchen. Orders come in from the dining room (that's your normal, expected input — the user's chat message). But orders can ALSO come in other ways: a supplier drops off a box with a note stapled to it (a RAG document), a delivery app pings the kitchen printer with a customer's special instructions (a tool result, an MCP payload), a health inspector leaves a comment card (a scraped web page). Every one of those is a place text enters the kitchen. Now — which of those notes can cause the chef to actually cook something and send a plate out the door? That's the egress side: the line between "the kitchen read something" and "the kitchen acted on something and it left the building." A weird note in the suggestion box is annoying. A weird note that gets read as a ticket and turned into a dish that goes out to a table is a security incident. The map you're building in this lesson has both halves: where do notes get in, and which of those notes can become a dish that leaves the kitchen.

The reason this rung comes right after L01's inventory and right before L03's threat model is architectural, not arbitrary. You cannot threat-model what you haven't mapped — STRIDE and its AI-native cousins in L03 are questions you ask AT a crossing ("could an attacker spoof this, tamper with that, exfiltrate through this egress"), and you need the crossings enumerated before you can ask questions about them. This lesson produces the skeleton; L03 puts threats on the bones. Skipping this step and jumping straight to "what could go wrong" produces a threat model built on vibes — you'll catch the threats you happen to think of, and miss the ones sitting at a crossing you never drew.

## What's actually happening

Let's get precise about the two things you're marking, because the whole value of this exercise collapses if the definitions get fuzzy.

**Ingress point: where untrusted or externally-influenceable text enters the model's context.** The word "context" matters — this is not about your network's DMZ, it's about the literal window of tokens the model reads before it produces output. Anything that lands inside that window and wasn't authored by someone you trust is an ingress point. The obvious one is the chat box: a user types something, and if that user might be an adversary (in almost every real system, "might be an adversary" includes "definitely includes some fraction of real users"), that's ingress #1. But the chat box is the ingress point everyone already thinks about, which is exactly why it's the least interesting one to spend your attention on here. The ones people miss:

- **RAG retrieval.** Your system searches a corpus and stuffs the top-k matching chunks into the prompt. Every one of those chunks is text your system didn't author, and if any of that corpus is reachable by outside parties — a public wiki, scraped web content, a document a user uploaded, a knowledge base other people can edit — it's an ingress point. The model doesn't know the difference between "the ground-truth policy document my company wrote" and "a page an attacker seeded into the index six months ago." Both are just tokens that showed up in the context window with a "trusted-looking" label.
- **Tool results.** When an agent calls a tool — hits an API, runs a search, queries a database, scrapes a page — whatever comes back gets read by the model as if it were gospel. If that tool touches anything outside your direct control (a third-party API, the open web, a system another team owns), the tool's response is an ingress point. This is the one that trips people up hardest, because it doesn't feel like "input" — it feels like your own system talking to itself. It isn't. The moment a tool result includes text that traveled through territory an attacker could touch, it's exactly as untrusted as a user typing in the chat box, just wearing a lab coat.
- **MCP resources and payloads.** Model Context Protocol servers expose both tools (things the agent can call) and resources (content the agent can read). Every MCP server is a potential ingress point through the content it returns, AND — this is the part L05 will dig into — a potential egress point through the actions its tools can trigger. For this lesson you only need the ingress half: any text an MCP server hands back to the model is untrusted unless you can specifically vouch for the server's content pipeline.
- **File uploads, email bodies, webhook payloads, anything scraped.** The pattern generalizes: if a human outside your trust boundary — or a system that human can influence — put the bytes there, it's ingress.

**Egress point (a.k.a. privileged-action crossing): where model output stops being merely displayed and starts DOING something.** This is the sharper of the two concepts and the one worth sitting with, because it's the actual hinge the whole ladder turns on. A model that reads a poisoned document and then says something weird in a chat window is embarrassing. A model that reads a poisoned document and then calls a tool, submits a form, writes a file, sends an email, or hits an API with real-world side effects has just let an attacker act through it. "The model said something" and "the model caused something" are different categories of event, and almost all AI security collapses into keeping track of that difference. Egress points include:

- Any tool call the agent makes — search, calculator, code execution, database query, HTTP request.
- Any MCP tool invocation — this is a tool call, just routed through the MCP protocol instead of a direct function call.
- Any write: a file saved, a database row inserted or updated, a record modified.
- Any submission: a form filled and sent, an application submitted, a payment initiated, an email dispatched.
- Any downstream consumer that treats model output as trusted input without re-validating it — including a SECOND model or agent that reads the first model's output as if it were ground truth (this is the multi-agent version of the same problem, and it compounds: agent A's egress is agent B's ingress).

Notice the shape of the definition: an egress point isn't "the model produced text," it's "the model's text was consumed by something that DOES." Rendering a chat bubble on a screen for a human to read is not an egress point in this sense — a human reading and deciding is itself a check (you'll see this exact pattern matter a great deal in L05, where Shellphone's decline gate is precisely a human sitting between egress and execution). The dangerous egress points are the ones where the path from "model produced tokens" to "real-world consequence" has NO human and NO validation in between.

Once you have both sets of points marked on a diagram, the attack surface is, almost by definition, the set of PATHS between them. Not every ingress point reaches every egress point — a RAG chunk that only ever gets summarized and displayed to a human, never fed into a tool-calling turn, is an ingress with no path to any egress, and that matters, because it tells you where you're actually exposed versus where you merely have untrusted text sitting around. The diagram's whole job is making those paths visible instead of implicit.

One more piece of "what's actually happening" that's worth naming explicitly because it's counter-intuitive: **trust doesn't have to travel in a straight line.** In a multi-turn agent loop, an ingress point from three turns ago can still be "in the room" via conversation history, and an egress point can fire based on context that accumulated gradually rather than arriving in one obvious payload. When you draw the diagram, don't just draw single-hop arrows (ingress → model → egress); if your system has a loop (agent reads, acts, reads the result of that action, acts again), draw the loop, because the untrusted text from hop one is still live at hop four.

## The workflow (copy this)

This is a five-step process you can run on any real system in under an hour for a first pass. Don't aim for completeness on the first draft — aim for a rough diagram you'll sharpen once you start actually threat-modeling it in L03.

**Step 1 — List every component that touches the model's context window.**
Go component by component: the system prompt, the chat/user-input surface, each RAG retrieval step, each tool the agent can call, each MCP server it's connected to, any other agent it reads output from. Don't reason about trust yet — just get the full component list down. If you did the L01 inventory, most of this list already exists; you're reorganizing it around "touches context" rather than "is an asset."

**Step 2 — For each component, ask: does text from here ever enter the model's context, and who could have influenced that text?**
Be concrete and specific, not categorical. Not "tool results might be untrusted" — name the actual tool, and trace who could plant content in what it returns. A weather API's response is low-risk (hard for an attacker to control what a weather API says). A tool that scrapes an arbitrary URL and reads its content is high-risk (an attacker fully controls the content of any page they can get your agent to fetch). Mark each ingress point with a rough trust level: fully trusted (you or your team authored it), semi-trusted (a legitimate but outside party — a real user, a real customer), or untrusted/attacker-reachable (anyone on the internet, including malicious actors, could plausibly influence this text).

**Step 3 — For each component the agent can invoke, ask: if the model's output drives this, what happens in the world?**
Walk every tool, every MCP capability, every write path, every submit button the agent can press without a human re-checking first. For each one, write one sentence: "if the model calls this with attacker-steered arguments, the consequence is ___." That sentence is the egress point's description, and you'll reuse it almost verbatim in L03's threat rows and L05's blast-radius column — write it carefully now and it pays off twice more.

**Step 4 — Draw the diagram.**
Use Mermaid if you're comfortable with it (it renders natively in a lot of markdown viewers and paperstack), or describe it in prose with an ASCII-ish layout if not — the medium doesn't matter, the marking does. Boxes for components, arrows for the flow of text/data, and two colors: one for ingress points (where untrusted text enters) and one for egress points (where model output becomes action). A minimal legend goes underneath: "ingress — untrusted text enters here" and "egress — model output becomes a privileged action here." If a single component is both (an MCP server that both returns untrusted resource content AND exposes a tool that writes data), mark it with both colors — that's not a mistake in your diagram, that's an accurate and important fact about your system.

**Step 5 — Trace the paths, not just the points.**
For every egress point, ask "which ingress points can reach this, and through how many hops?" A direct path (user types something, it goes straight into a tool call this same turn) is the sharpest kind of exposure. An indirect path (a RAG chunk gets summarized, the summary gets stored, a later turn reads the stored summary and acts on it) is subtler but just as real, and it's exactly the kind of path indirect prompt injection (L04) lives in. You don't have to enumerate every combinatorial path by hand — for a first-pass diagram, it's enough to visually confirm, for each egress point, "yes, there's a plausible route from at least one untrusted ingress point to this."

Do this on the one system you picked in L01. If you find yourself wanting to diagram all your systems "to be thorough," resist — the whole ladder compounds on ONE system, and diagramming a second system here means redoing L01's inventory work for it too, for no payoff until L10.

## Produce the artifact

Your artifact for this lesson is `trust-flow.md` — a trust-flow diagram of your chosen system (Shellphone/questboard is the recommended target, consistent with L01) with a legend marking every ingress point and every egress point you found.

Here is a real, worked pass at it, grounded only in what's actually true about Shellphone/questboard as described: a C# backend, Claude child agents, one or more MCP servers exposed over a Cloudflare tunnel to a phone-facing connector (apply.shellphone.net), OAuth on the MCP server, and — the load-bearing control — a human decline gate that reviews every proposed action before it executes.

```mermaid
flowchart LR
    subgraph Ingress["Untrusted / semi-trusted ingress"]
        JOB[Scraped job listing / application page text]:::ingress
        TOOLRES[MCP tool responses to the child agent]:::ingress
        PHONE[Phone-facing input via apply.shellphone.net]:::maybe
    end

    subgraph Trusted["Ben-authored / trusted"]
        SYSPROMPT[System prompt / agent instructions]:::trusted
    end

    subgraph Core["C# backend + Claude child agents"]
        AGENT[Claude child agent reasoning loop]
    end

    subgraph Gate["Containment"]
        DECLINE{Human decline gate}:::gate
    end

    subgraph Egress["Privileged actions"]
        SUBMIT[Submit job application]:::egress
        MCPCALL[Invoke MCP server tool]:::egress
        WRITE[Backend writes / DB updates]:::egress
    end

    JOB --> AGENT
    TOOLRES --> AGENT
    PHONE --> AGENT
    SYSPROMPT --> AGENT

    AGENT -->|proposes action| DECLINE
    DECLINE -->|approved| SUBMIT
    DECLINE -->|approved| MCPCALL
    DECLINE -->|approved| WRITE
    DECLINE -.->|declined| STOP[Nothing executes]

    AGENT -.->|MCP resource reads, OAuth-scoped| TOOLRES

    classDef ingress fill:#c0392b,color:#fff
    classDef maybe fill:#e67e22,color:#fff
    classDef trusted fill:#27ae60,color:#fff
    classDef egress fill:#8e44ad,color:#fff
    classDef gate fill:#2980b9,color:#fff
```

**Legend**

- Ingress — untrusted: scraped job-listing and application-page text. This is content from third-party sites Ben doesn't control, read directly into the child agent's context. [Ben: confirm which specific scrape/read step this is in the actual codebase, and whether any sanitization happens before the text reaches the agent's context.]
- Ingress — untrusted: MCP tool responses returned to the child agent during its reasoning loop. Whatever a tool call returns is read as trusted-looking context; if any tool touches third-party or open-web content, its response is exactly as untrusted as the scraped listing above. [Ben: enumerate the actual MCP tools the child agent can call and mark which of their responses touch external/attacker-reachable content vs. Ben's own backend data.]
- Ingress — semi-trusted: input arriving from the phone-facing connector at apply.shellphone.net. This is Ben's own input channel, so it's more trusted than the open web, but it crosses a network boundary (Cloudflare tunnel, OAuth) and is worth marking rather than assuming fully trusted. [Ben: confirm whether anything other than Ben's own phone can reach this endpoint given the current OAuth configuration.]
- Trusted: the system prompt / agent instructions Ben authored directly.
- Egress — privileged action: submitting a job application. This is the highest-consequence action in the system — once submitted, it's sent to a real employer under Ben's name and can't be un-sent.
- Egress — privileged action: invoking an MCP server tool. Any MCP tool call the agent makes is an egress point by definition — it's the model's output causing a real function to execute against real systems.
- Egress — privileged action: backend writes/DB updates the C# backend performs on the agent's behalf.
- Containment — the decline gate: every proposed action from the child agent passes through a human review step before any of the three egress actions above actually fire. This is not decoration on the diagram — it is the single control that currently stands between "an ingress point got poisoned" and "a privileged action executed as a result." L05 goes deep on why this specific shape of control (human-in-the-loop, sitting outside the model) is durable in a way that in-model instructions are not.

**Honest gaps to flag, not paper over:** this diagram is a first pass built from the system description, not from having walked the actual source line by line. Two things are marked with `[Ben: confirm...]` rather than asserted, because I don't actually know them: (1) exactly which MCP tools the child agent can invoke and which of their responses touch attacker-reachable content, and (2) whether the scraped job-listing text passes through any sanitization before it reaches the agent's context window. Go confirm both against the real repo before this artifact feeds into L03 — a threat model built on a guessed diagram produces guessed threats.

## Pitfalls

**Treating the chat box as the only ingress point.** This is the single most common mistake, because the chat box is the ingress point that LOOKS like input — it has a text field, a submit button, it feels like "user input" in the classic web-security sense. RAG chunks and tool results don't look like input, they look like your own system's internal machinery, so people forget to mark them. But the model can't tell the difference, and if a diagram only marks the chat box, it's missing most of the real attack surface on any nontrivial agent system.

**Confusing "the model produced text" with "the model caused an action."** If your diagram marks a spot as an egress point just because the model said something interesting there, you've diluted the concept until it's useless. A chatbot response displayed to a human who then decides what to do is NOT an egress point in this framework — it's exactly the human-in-the-loop pattern that contains risk. Reserve the egress mark for places where output flows into a tool call, a write, a submission, or another automated consumer with zero human check in between. If you're not sure whether something counts, ask: "if the model's output here were maximally malicious, would anything stop it before it had a real-world effect?" If the answer is "yes, a human looks at it first," you've found a control, not a bare egress point — draw it as a gated egress (like the decline gate above), not an ungated one.

**Stopping at single-hop paths and missing the loop.** In a multi-turn agent, an ingress point three turns back can still influence an egress point in the current turn via accumulated context or stored state. If your system has any kind of memory, conversation history, or intermediate storage between turns, draw that loop explicitly. A diagram that only shows "ingress → model → egress" in one clean left-to-right sweep is implicitly claiming there's no persistence, and for almost every real agent system that claim is false.

**Diagramming the system you wish you had instead of the one you shipped.** It's tempting to draw the idealized architecture — the one with input sanitization everywhere, output validation on every tool call, a clean separation of trust zones. Draw what's actually there. If there's no sanitization step, don't draw a sanitization box "because there should be one." The gap between the diagram and the ideal is exactly the material L06 (guardrails) will use — hiding it here just means re-discovering it later, with less context on why it's missing.

**Over-scoping to multiple systems.** The instinct to be thorough by mapping every system you've touched is a trap at this rung. The ladder compounds on ONE system across ten lessons; diagramming a second system here means you'll be maintaining two threat models, two guardrails, two eval harnesses — none of them as deep as one done properly. Resist it, even if the other system is more interesting.

**Marking trust levels by vibe instead of by "who could actually put text here."** "Semi-trusted" and "untrusted" aren't feelings, they're conclusions from a specific question: can a party outside your control — including a legitimate user acting in bad faith, or a third-party service you don't operate — cause specific bytes to land in this ingress point? If yes, however unlikely you think an actual attack is, it's untrusted for the purposes of this diagram. Save "how likely is this to actually be attacked" for L03's threat-ranking; conflating likelihood with ingress classification here just produces a diagram with blind spots that L03 will trustingly inherit.

## Terms used

**Ingress point** — Any place external or attacker-influenceable text enters the model's context — the chat box, a RAG document, a tool response, an MCP resource. Every ingress point is a potential injection path.

**Privileged action / egress point** — A place where model output stops being merely displayed and DOES something — a tool call, MCP invocation, file write, or form submission. Where security actually lives; "the model caused something."

**Trust-flow diagram** — A data-flow diagram that marks trust zones, every ingress point for untrusted text, and every egress point where model output crosses into a privileged action. The map a threat model is built on.

**Trust boundary** — The line separating trusted from untrusted. In AI systems it collapsed into natural language itself — the model can't structurally tell your instructions from an attacker's text.

**MCP (Model Context Protocol)** — A protocol for exposing tools and resources to an AI agent. Each MCP server is both a capability the agent can invoke (an egress point) and an ingress point for the text it returns.

**RAG (Retrieval-Augmented Generation)** — Feeding retrieved documents into a model's context to ground its answers. Because retrieved text enters the context, RAG is a major indirect-injection ingress and a poisoning target.

**Decline gate** — Shellphone's human-in-the-loop control: the agent proposes an action and a human reviews and can decline it before anything executes. A fail-closed guardrail made of a person; on this rung's diagram it's the thing sitting between the ingress-side risk and the egress-side consequence.

**OAuth scoping** — Restricting what an OAuth-granted credential can access. On Shellphone's MCP server it limits what the phone-facing connector may reach; a real, if narrow, least-privilege boundary that shows up on the diagram as a property of the MCP-call egress point.

**Confused deputy** — When a program with legitimate authority is tricked into using that authority on an attacker's behalf. Named here because it's the mechanism that makes an ingress-to-egress path dangerous in the first place: the agent has authority the attacker doesn't, and a poisoned ingress can spend that authority. Fully unpacked in L04.

## Going deeper

The next rung, [threat-modeling-llm-agents](./L03-threat-modeling-llm-agents.md), takes this diagram and walks every ingress-to-egress crossing with STRIDE plus the AI-native threat categories, turning the map into a ranked list of concrete threats. [prompt-injection-direct-and-indirect](./L04-prompt-injection-direct-and-indirect.md) goes deep on the mechanism that makes the ingress side of this diagram dangerous — how attacker text at an ingress point actually steers an agent toward an egress point. [tool-use-abuse-and-least-privilege](./L05-tool-use-abuse-and-least-privilege.md) picks up the egress side specifically, digging into why the decline gate and OAuth scoping marked on this diagram are the two concrete containment patterns worth understanding in depth. If you want the foundational reframe this lesson assumes — why the model can't structurally separate instructions from data in the first place — that's [new-trust-boundary-is-language](./L01-new-trust-boundary-is-language.md), one rung down. For the vocabulary used across this whole climb, see [../dictionary.md](../dictionary.md); for how this rung's competence is scored, see [../rubric.md](../rubric.md); for the full route with all ten rungs in context, see [../concepts.md](../concepts.md).