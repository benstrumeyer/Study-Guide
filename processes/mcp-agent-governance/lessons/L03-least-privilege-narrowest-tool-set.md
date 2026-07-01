# Least Privilege — the Narrowest Tool Set That Does the Job

> The agent gets a hand-picked minimal tool set; everything else is absent from the tool list — not merely discouraged in the prompt.

**Tier:** Novice · **Lesson handle:** A written tool manifest for one agent role in the Interpret estate, listing every exposed tool with a one-sentence justification and explicitly naming at least three tools that were considered and excluded.

---

## Intuition

Imagine you hire a temp worker to pull a stack of survey completion reports from a filing cabinet. You hand them a single key — the one that opens the cabinet drawer labeled "Completion Reports." You do not hand them the master key ring, the key to the HR files, the key to the server room, or the key to the front door. You hand them one key. If they lose it, or if they turn out to be untrustworthy, the blast radius is exactly one cabinet drawer.

Now imagine you hand them the master key ring instead and say, "Please only open the Completion Reports drawer." The instruction is polite. The risk is not. The keys still open every door. A bad moment — confusion, a social engineering call, a corrupted model output — and the whole building is accessible.

This is the core intuition of least privilege: **the tool list is the key ring.** Absent tools are absent keys. A prompt instruction that says "don't touch PII" is not a missing key — it is a polite note taped to a key that is still in the agent's pocket.

With AI-generated glue code — the kind spun out by Lovable, Cursor, Copilot, or Codex in an afternoon — the default behavior is to grant the broadest service-role credentials available, because that makes the demo work immediately. Nobody building a quick integration pauses to scope it down. The result is that every agent scaffold that ships from those tools starts with the master key ring. Hardening it means deliberately removing keys one by one until only the necessary ones remain. That removal is the actual engineering act. Trusting the prompt to enforce it is not engineering — it is wishful thinking.

---

## What's actually happening

### Default-deny as the foundation

A well-governed agent runtime exposes tools through an explicit allowlist. The agent session is initialized with a tool manifest: a concrete list of callable functions. Anything not on that list does not exist, from the model's perspective. The model cannot call a tool it cannot see. This is default-deny: the default for any capability is "absent," and you opt in by adding it to the manifest.

This is categorically different from prompt-level restrictions. A prompt instruction ("do not call the delete endpoint") is a behavioral constraint on the model's output. It is subject to the model's instruction-following quality, prompt injection attacks, long-context drift, and adversarial inputs. A missing tool, by contrast, is a structural constraint on what the session can even express. No amount of prompt manipulation causes an absent tool to be called. The runtime enforces it before any model output is evaluated.

### The surface area problem with AI-generated glue

Interpret's integration estate is, by its own description, a fragmented set of SaaS tools wired together with AI-generated glue: REST connectors, webhooks, OAuth flows, ETL jobs. Tools like Lovable and Cursor can produce a working integration in hours. But "working" and "scoped" are not the same thing. The default credential those tools use is typically whatever the developer was authenticated as — which in practice is often an admin or a broad service account. The integration works because it can touch everything. The integration is dangerous for the same reason.

When you then drop an LLM agent into that integration, the agent inherits whatever the integration can reach. If the underlying API client has write access to participant PII records, the agent has write access to participant PII records, regardless of what the system prompt says. The surface that must be hardened is not the model's behavior. It is the tool manifest and the credentials behind each tool.

### Per-tool justification discipline

The practice that makes least privilege real is per-tool justification: for every tool you expose to an agent, you must be able to complete the sentence, "This agent needs this tool because it cannot accomplish its task without it, and there is no narrower alternative." If you cannot complete that sentence, the tool should not be on the list.

This discipline surfaces two common mistakes:

1. **Convenience tools.** Developers add a "get full participant record" tool because it is already implemented and easy to call. But the agent only needs the participant's completion status. The right tool returns completion status and nothing else. The full-record tool is a convenience that hands PII to the model unnecessarily.

2. **Future-proofing.** "We might need write access later" is not a justification. Tool manifests should be rewritten when requirements change. Adding permissions speculatively creates attack surface that exists for months or years before the use case that supposedly justified it actually materializes — if it ever does.

### The capability surface across the estate

For Interpret's agent estate, the surface looks roughly like this: there are agents that serve the panel management function, agents that support fielding operations, agents that power reporting and analytics, and agents that handle internal ops tasks. Each of those roles needs a different, narrow tool set.

A panel read agent needs to return participant IDs and status flags — not names, not contact details, not screening answers. A fielding proposal agent needs to propose an invitation action — not execute it, not read PII, not touch payment records. A reporting agent needs to return aggregate counts with suppression rules applied — not row-level data, not identifiable records. An ops agent needs a tightly scoped set of admin tools — not broad service credentials that touch participant-facing systems.

The diagram below maps this surface concretely.

```mermaid
flowchart TD
    AGENT["Agent\n(LLM session)"]

    subgraph PANEL ["Panel Domain"]
        P1["get_participant_status\n(ID + status, no PII)"]
        P2["get_panel_segment_count\n(aggregate only)"]
    end

    subgraph FIELDING ["Fielding Domain"]
        F1["propose_invitation_action\n(propose-only, gated)"]
        F2["propose_reminder_action\n(propose-only, gated)"]
    end

    subgraph REPORTING ["Reporting Domain"]
        R1["get_aggregate_metrics\n(suppressed aggregates)"]
        R2["get_completion_rate\n(read-only)"]
    end

    subgraph OPS ["Ops Domain"]
        O1["get_job_run_status\n(read-only)"]
        O2["trigger_retry\n(scoped, logged)"]
    end

    EXCLUDED["everything else\n(write PII, delete records,\nexport full panel, admin credentials,\npayment tools, CRM full-access…)"]

    AGENT -- "read-only" --> PANEL
    AGENT -- "propose-only" --> FIELDING
    AGENT -- "read-only aggregates" --> REPORTING
    AGENT -- "minimal scoped" --> OPS
    EXCLUDED -. "NOT connected\n(absent = uncallable)" .-> AGENT
```

*The capability surface for a typical Interpret agent: four narrow domain slices connected with typed access, and an explicit representation of everything that is absent by design.*

### Removing a tool costs nothing

This is worth stating plainly because it is counterintuitive: removing an unneeded tool from an agent's manifest costs nothing at runtime. The agent completes its task using the tools it has. The absent tools never run. There is no performance penalty, no feature degradation, no user-visible change — only a smaller breach surface. Least privilege is not a tradeoff. It is a design choice with no downside on the capability side and significant upside on the safety side.

The reason it does not happen by default is that it requires deliberate attention during design. It is an act of discipline, not an act of configuration. The developer must ask, "What does this agent actually need?" and then stop adding things once the answer is satisfied.

---

## The workflow (copy this)

**Use this process every time you scope an agent for a new task.**

**Step 1 — Name the job.**
Write one sentence: what task does this agent perform, start to finish? Be specific. "Help with panel management" is not specific. "Return completion status for a given participant ID so a researcher can see whether the person finished the survey" is specific.

**Step 2 — List the minimum tools.**
For each step in the task, name the tool that covers it. Ask: is there a narrower version of this tool? (Read-only instead of read-write? Aggregate instead of row-level? Status-only instead of full record?) If yes, use the narrower version. If the narrower version doesn't exist, build it before you deploy the agent.

**Step 3 — Write the justification for each tool.**
One sentence per tool: "This agent needs [tool] because [specific reason tied to the task]." If you cannot write the sentence, remove the tool.

**Step 4 — List what you considered and excluded.**
For at least three tools that came up during design and were cut, write: "Excluded [tool] because [the task can be accomplished without it / it exposes more than necessary]." This list is your audit trail for the scoping decision.

**Step 5 — Map the credential behind each tool.**
What service account or OAuth scope does each tool use? Is it the narrowest scope that covers the action? A tool that calls a read endpoint should use a read-only credential, not an admin credential that happens to work for reads.

**Step 6 — Review the manifest before any deployment.**
Have someone who did not build the agent read the manifest and the justification document. Ask them: does anything on this list surprise you? Surprises are the signal that a tool snuck in without a clear justification.

---

## Produce the artifact

Write a **tool manifest document** for one agent role in the Interpret estate. Choose a role from the list below or propose your own equivalent.

Suggested roles:
- Panel status lookup agent (researcher asks: "did participant X finish the study?")
- Fielding proposal agent (researcher asks: "send a reminder to segment Y")
- Reporting summary agent (researcher asks: "what is the completion rate for project Z?")

Your document must contain:

1. **Agent name and role** — one sentence.
2. **Task description** — one paragraph, specific enough that a new engineer could implement the tool set from it.
3. **Tool manifest** — a table with columns: Tool Name | Action Type | Credential Scope | Justification.
4. **Excluded tools** — at least three tools you considered and cut, each with a one-sentence reason.
5. **Narrowing decisions** — at least one place where you chose a narrower tool over a broader one (e.g., "status-only" over "full record"), with a note on why.

The document should be producible in 30 minutes. If it takes longer, the scope is unclear and needs to be simplified before the agent is built.

---

## Pitfalls

**Pitfall 1: Conflating prompt instructions with access controls.**
"I told it not to touch PII in the system prompt" is not a control. Prompt instructions are enforced by the model's instruction-following, which is probabilistic and subject to degradation. Tool absence is enforced by the runtime, which is deterministic. These are not equivalent. Never rely on a prompt instruction to prevent a capability that the tool manifest grants.

**Pitfall 2: Broad service credentials behind narrow-looking tools.**
A tool called `get_participant_status` looks narrow. If it uses an admin credential that grants the API client full read-write access to the participant table, it is not narrow — it is a narrow label on a wide credential. The credential must be scoped, not just the tool name. Check the OAuth scopes or service account permissions behind each tool.

**Pitfall 3: "We'll need it later" additions.**
Speculative tool additions are technical debt with a security tax. Every tool on the manifest is a vector. Add tools when the use case is real, not when someone imagines it might be useful. The manifest is a living document — update it when requirements change.

**Pitfall 4: Inheriting the glue stack's credentials.**
When Lovable or Cursor generates an integration, it uses whatever credentials were active during development. Those credentials are almost never scoped correctly for production. Before any AI-generated integration touches participant data, audit the credentials it runs under and replace them with purpose-built service accounts scoped to exactly what the integration needs.

**Pitfall 5: Forgetting that read tools can still leak.**
A read-only tool that returns a full participant record — name, email, screener answers, device fingerprint — is still a data exposure risk if that data lands in model context. Least privilege on the tool manifest is necessary but not sufficient. The output of each tool must also be scoped to what the model actually needs. (This is covered in depth in L04.)

**Pitfall 6: Not writing down the exclusions.**
If you don't record what you chose not to expose and why, the next developer doesn't know the decision was deliberate. They assume the missing tool was an oversight and add it. The written manifest — including the excluded-tools list — is what makes the scoping decision durable across team changes.

---

## Terms used

**Tool manifest** — The explicit list of callable tools provided to an agent at session initialization. Tools not on the manifest cannot be called.

**Default-deny** — A design posture in which no capability is available unless explicitly granted. The absence of a permission is the default; presence requires a positive decision.

**Least privilege** — The principle that an actor (human or automated) should have access to exactly the resources and capabilities needed to perform its function, and no more.

**Capability surface** — The total set of actions an agent can take, defined by the union of its tool manifest and the credentials behind those tools.

**Service account** — A non-human credential used by an application or integration to authenticate to an API. Service accounts are typically scoped to the permissions the application needs, not to the permissions of any individual human user.

**OAuth scope** — A declared, granular permission within an OAuth authorization flow. Scopes limit what an access token can do (e.g., `read:participants` vs. `write:participants` vs. `admin`).

**Prompt injection** — An attack in which adversarial content in the model's input attempts to override or subvert the system prompt's instructions. Prompt-level controls are vulnerable to this; tool manifest controls are not.

**Credential audit** — The process of reviewing what service account or OAuth scopes back each tool in the manifest, to confirm the underlying credentials are as narrow as the tool's name implies.

**Excluded-tools list** — A documented record of tools that were considered during agent design and deliberately omitted, with reasons. Makes scoping decisions durable and reviewable.

**Narrowing decision** — A design choice to use a more restricted version of a capability (e.g., a status-only read instead of a full-record read) rather than a broader one that technically works.

---

## Going deeper

The mental model to carry forward: **the tool manifest is the contract, not the prompt.** The prompt describes what the agent should do with what it has. The manifest determines what it has. Contracts enforced by the runtime are not negotiable; contracts enforced by language model outputs are.

In Interpret's estate, this matters most at the intersection of the panel PII and the AI-generated glue. The glue was built fast and works broadly. The discipline of least privilege is what converts "works broadly" into "works safely." That conversion does not happen by re-prompting the model. It happens by sitting down with the tool manifest, writing the justifications, writing the exclusion list, and auditing the credentials. It is documentation work as much as it is engineering work, and the documentation is the proof that the decision was deliberate.

When you can hand a non-technical owner a one-page tool manifest for an agent that touches her participant PII — with every tool justified, every exclusion explained, and every credential scoped — you have given her something she can audit without a computer science degree. That is the version of agent governance she can trust near her panel. That is the version worth building.

The next lesson (L04) covers what happens even after the tool list is scoped correctly: making sure the data those tools return does not carry PII into model context where it cannot be controlled.
