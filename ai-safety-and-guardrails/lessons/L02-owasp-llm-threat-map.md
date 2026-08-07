# The Threat Map: OWASP Top 10 for LLMs
> A shared vocabulary for the ways LLM features fail, so you can name a risk instead of vaguely worrying about it.

**Tier:** 2/10 - Beginner — The Threat Map | **Lesson handle:** `owasp-llm-threat-map`

## Intuition

Lesson 1 gave you the core mental shift: model output is untrusted input to whatever reads it next. That's true, but it's also abstract. If someone asks you "what could go wrong with this AI feature we're shipping," saying "well, output is untrusted" doesn't get you very far. You need a checklist of *specific* failure shapes, and a name for each one, so you can point at your feature and say "this one, this one, and this one apply to us — the rest don't."

That's what the OWASP Top 10 for LLM Applications gives you. OWASP (the Open Web Application Security Project) is the same organization behind the classic OWASP Top 10 for web apps — the list that taught a generation of engineers to say "SQL injection" and "broken access control" instead of "the database thing" and "the permissions thing." The OWASP GenAI Security Project did the same exercise for LLM-powered applications: they cataloged the recurring ways these systems get exploited or fail, ranked them, and gave each one a name and a number.

You are not memorizing this list to recite it in an interview (though it helps there too). You're memorizing it because it's a **triage tool**. Every time you build or review an AI feature, you should be able to run down this list and ask, for each item, "are we exposed to this, and if so, how bad?" Most features are exposed to three or four of the ten, heavily exposed to one or two, and essentially immune to the rest. Knowing which is which is the whole game of scoping AI security work sanely instead of either ignoring it or trying to defend against everything at once.

## What's actually happening

The OWASP Top 10 for LLM Applications (current edition: 2025, designated LLM01:2025 through LLM10:2025) is maintained by the OWASP GenAI Security Project. It is a **prioritized list of risk categories**, not a set of specific vulnerabilities — each entry is a *class* of failure that shows up across many different LLM applications, from chatbots to RAG systems to autonomous agents.

Here is the list, each one described just deep enough that you can recognize it — the deep-dive lessons for most of these come later in this ladder:

1. **LLM01: Prompt Injection** — Attacker-crafted input (direct, from the user, or indirect, smuggled in through a document, email, web page, or tool output the model reads) overrides or subverts the developer's intended instructions. This is the risk you already met conceptually in Lesson 1; it's ranked #1 because it's the entry point for a huge share of everything else on this list. Full treatment in Lesson 3.

2. **LLM02: Sensitive Information Disclosure** — The model reveals PII, credentials, proprietary business data, or its own system prompt in its output, either because it was trained/fine-tuned on sensitive data, because sensitive data was in its context window, or because an attacker manipulated it into disclosing something it had access to. Full treatment in Lesson 6.

3. **LLM03: Supply Chain Vulnerabilities** — Risk introduced by the components you didn't build: a compromised or poisoned pretrained model, a malicious fine-tuning dataset, a vulnerable third-party plugin, or an unvetted LoRA adapter pulled from a public hub. This is the "you are trusting other people's artifacts" risk — analogous to dependency supply-chain risk in ordinary software, just with model weights and training data instead of npm packages.

4. **LLM04: Data and Model Poisoning** — An attacker deliberately corrupts training, fine-tuning, or embedding data so the model learns a backdoor, a bias, or a trigger phrase that produces attacker-chosen behavior later. This is distinct from prompt injection: injection manipulates a request at inference time; poisoning manipulates the model (or its knowledge base) *before* any request happens.

5. **LLM05: Improper Output Handling** — The application takes the model's output and feeds it downstream — into HTML, a SQL query, a shell command, a URL, another tool's argument list — without validating or escaping it first. This is the direct consequence of the "output is untrusted input" principle: if you don't treat it as untrusted, this is what happens. Full treatment in Lesson 4.

6. **LLM06: Excessive Agency** — The application grants the model more autonomy, permissions, or tool access than the task requires, so a manipulated or simply mistaken model output can trigger a real-world action (send an email, delete a record, place an order) with no human check. Full treatment in Lesson 7.

7. **LLM07: System Prompt Leakage** — A specific, common form of disclosure where the system prompt itself — which often encodes business logic, internal tool names, or security assumptions — gets extracted by an attacker, and worse, the system was relying on that prompt staying secret as a security control. Related to LLM02 but important enough to get its own slot in the 2025 edition. Touched on in Lesson 6.

8. **LLM08: Vector and Embedding Weaknesses** — Risks specific to retrieval-augmented generation (RAG) pipelines: embedding inversion attacks that reconstruct source text from vectors, poisoned documents injected into a shared vector store, or access-control gaps where a retriever pulls a document the requesting user shouldn't be able to see. Relevant background for Lesson 5's grounding discussion.

9. **LLM09: Misinformation** — The model produces confident, plausible, and wrong output — the risk you'd colloquially call "hallucination" — and the application or its users act on it as if it were fact. Full treatment in Lesson 5.

10. **LLM10: Unbounded Consumption** — Nothing caps how much a user (or attacker) can make the model do: unlimited requests, unbounded context length, unbounded output length, no cost ceiling. This covers both denial-of-service (make the app unusable) and "denial-of-wallet" (run up the API bill) attacks. Full treatment in Lesson 8.

Notice the shape of this list: it mixes **attack techniques** (prompt injection), **architectural risk categories** (excessive agency, unbounded consumption), and **outcome categories** (misinformation, sensitive information disclosure). That's intentional — OWASP isn't trying to give you a clean taxonomy with orthogonal axes, it's trying to give you the ten things practitioners kept getting bitten by. Don't fight the list's structure; use it as a checklist, not a formal ontology.

> **Common misconception:** "My app doesn't do RAG, so LLM08 (vector and embedding weaknesses) doesn't apply, and since that's the only one that mentions retrieval, I don't need to think about grounding or citations." Vector/embedding weaknesses is about the *retrieval pipeline's* security, not about hallucination in general — those are different items (LLM08 vs. LLM09). A plain chatbot with no RAG at all is still fully exposed to LLM09 (misinformation), because the model can hallucinate regardless of whether it's retrieving anything. Ruling out one item never rules out the others by association — check each independently.

## The workflow (copy this)

The move this lesson teaches is **triage**, not memorization-for-its-own-sake. Given any LLM-powered feature, walk the list and classify your exposure.

```mermaid
flowchart TD
    A["New or existing AI feature"] --> B{"Does it read text\nan attacker could influence?\n(user input, docs, web pages,\ntool results, emails...)"}
    B -->|Yes| C["LLM01 Prompt Injection: in scope"]
    B -->|No| D["LLM01: low priority"]
    C --> E{"Does its output get\nparsed, rendered, or\nexecuted downstream?"}
    D --> E
    E -->|Yes| F["LLM05 Improper Output Handling: in scope"]
    E -->|No| G["LLM05: low priority"]
    F --> H{"Can it take actions or\ncall tools with real\nside effects?"}
    G --> H
    H -->|Yes| I["LLM06 Excessive Agency: in scope"]
    H -->|No| J["LLM06: low priority"]
    I --> K{"Does it see PII, secrets,\nor a system prompt worth\nprotecting?"}
    J --> K
    K -->|Yes| L["LLM02 / LLM07 Disclosure: in scope"]
    K -->|No| M["LLM02/07: low priority"]
    L --> N["Repeat for LLM03, 04, 08, 09, 10\nagainst the same feature"]
    M --> N
```
**One flowchart, ten checks — most features light up on three or four branches and stay dark on the rest.**

For each of the ten, ask three questions:

1. **Exposure** — Does this feature have the shape that makes this risk possible at all? (No tool access → LLM06 is moot. No user-supplied or web-sourced text in context → LLM01 is much less relevant.)
2. **Blast radius** — If this risk fires, what's the worst plausible outcome? A hallucinated fun-fact in a trivia bot is not the same severity class as a hallucinated dosage in a medical assistant.
3. **Existing control** — Do you already have a mitigation in place (even an incidental one, like "this tool call always requires a human click to confirm")? If yes, note it; if no, that's your gap.

Do this once per feature, in writing, before you ship it — not as a retroactive audit after an incident. Ten rows, three columns: Risk / Exposed? / Existing control. That table *is* the artifact.

## Produce the artifact

Pick one AI feature — real (something you're building or reviewing) or hypothetical (e.g., "a customer support chatbot that can read a user's order history and issue refunds up to $50"). Produce a **threat-map table**: ten rows (LLM01–LLM10), and for each row, one to two sentences answering:

- **Exposed?** Yes / No / Partial, with a one-clause reason.
- **If yes, worst case?** The concrete bad outcome, not a vague "security issue."
- **Existing or planned control?** Name it, or write "none — gap."

Example row for the refund-bot hypothetical:

| Risk | Exposed? | Worst case | Control |
|---|---|---|---|
| LLM06 Excessive Agency | Yes — bot can call `issue_refund` | Manipulated or hallucinated refund call drains funds | None yet — gap: needs human confirmation gate |
| LLM08 Vector/Embedding Weaknesses | No — no RAG/vector store in this feature | n/a | n/a |

Do all ten rows. This table is the thing you'd actually bring to a design review — it's the deliverable this whole lesson is building toward.

## Pitfalls

- **Treating the list as a fixed spec instead of a living project.** The OWASP GenAI Security Project revises this list (the 2025 edition replaced the 2023 one, and item names/numbers shifted — "Insecure Output Handling" became "Improper Output Handling," "Model Denial of Service" became part of "Unbounded Consumption"). Don't hardcode "LLM06 is always Excessive Agency" into a slide deck you'll reuse for years without checking the current version.
- **Marking everything "exposed: yes" to be safe.** That defeats the purpose. If your feature has zero tool access, LLM06 is genuinely low priority — say so. A threat map where every row is "yes, critical" is as useless as one where every row is "no."
- **Confusing adjacent categories.** LLM02 (Sensitive Information Disclosure) and LLM07 (System Prompt Leakage) overlap but aren't identical — LLM07 is specifically about the system prompt being extracted and about the app having relied on its secrecy as a control. LLM04 (Data and Model Poisoning) and LLM01 (Prompt Injection) both involve "bad input," but poisoning corrupts the model or its knowledge base ahead of time, while injection manipulates a live request. Getting the boundaries slightly fuzzy is normal; getting them backwards when you're briefing a team is not.
- **Using this list as your only security process.** The threat map tells you *what* to worry about, not *how* to fix it. Producing a table and closing the ticket without ever building the actual control (output validation, a confirmation gate, a rate limiter) is threat-map theater — see Lesson 10 for why structural controls beat this kind of checklist-only compliance.
- **Applying the list only at launch.** Features grow new tool access, new data sources, and new user bases over time. A chatbot that started read-only and later got a `send_email` tool bolted on needs its threat map re-run — LLM06 just went from "not exposed" to "exposed."

## Terms used

- **OWASP** — Open Web Application Security Project; a nonprofit foundation that publishes widely-adopted, freely available security guidance, including the classic web-app Top 10 and (via its GenAI Security Project) the LLM-specific Top 10 used in this lesson.
- **OWASP GenAI Security Project** — the OWASP working group that researches and maintains the Top 10 for LLM Applications and related generative-AI security guidance.
- **Risk category / risk class** — a named bucket for a recurring *shape* of failure (e.g., "prompt injection"), as opposed to one specific bug or incident.
- **Indirect prompt injection** — malicious instructions delivered to the model not through the direct user prompt, but through content the model reads as part of its context (a web page, a document, a tool's return value). Introduced here; fully covered in Lesson 3.
- **Excessive agency** — an application granting an LLM more permission, autonomy, or tool access than its task requires, such that a bad output can cause a bad real-world action.
- **Denial-of-wallet** — an abuse pattern where an attacker doesn't crash your service, but runs up its metered API/compute costs until the bill (or a budget cap) becomes the effective outage.
- **Blast radius** — the scope of damage if a given risk actually fires; used here as a triage question, not a formal metric.

## Going deeper

- OWASP Top 10 for Large Language Model Applications — the official project page and current PDF, published by the OWASP Foundation / OWASP GenAI Security Project. Read the full descriptions and the version history to see how the list has evolved.
- The OWASP GenAI Security Project's broader output (beyond the Top 10) includes guidance on topics like agentic AI security and LLM red-teaming — worth a skim once you've internalized the core ten, since several later lessons in this ladder (7, 8, 9) map directly onto that expanded guidance.
- The original OWASP Top 10 for web applications is worth knowing even if you never do classic appsec — several LLM-list items (Improper Output Handling, Supply Chain Vulnerabilities) are direct conceptual descendants of web-app risk categories (injection, vulnerable components), and seeing the lineage makes both lists easier to remember.

## Check yourself

1. Name the OWASP LLM Top 10 item that covers a model revealing its own system prompt, and explain how it differs from the more general "sensitive information disclosure" item.
2. A purely read-only internal Q&A bot has no tools, no write access to any system, and only answers questions from a fixed internal knowledge base (no live web browsing, no user-uploaded documents). Which OWASP LLM Top 10 items would you mark "low priority" for this feature, and why?
3. What's the difference between LLM01 (Prompt Injection) and LLM04 (Data and Model Poisoning) — both involve an attacker introducing malicious content, so what distinguishes them?
4. Why is "Improper Output Handling" (LLM05) listed as a separate risk from "Prompt Injection" (LLM01), given that injection is often what produces the dangerous output in the first place?
5. Your team ships a feature with a completed threat-map table, then six months later adds a new tool that lets the bot cancel subscriptions. What should happen to the threat map, and which specific row is most likely to change status?

<details><summary>Answers</summary>

1. **LLM07: System Prompt Leakage.** It differs from LLM02 (Sensitive Information Disclosure) in that it's specifically about the system prompt being extracted, and critically, about the application having treated the system prompt's secrecy as a security control — LLM07 exists as its own item because that pattern (embedding business logic or safety rules only in a "hidden" prompt, then having it extracted) is common and severe enough to call out separately from general PII/data leakage.

2. Likely low priority: **LLM06 (Excessive Agency)** — no tools, no write access, so a bad output can't trigger a real-world action. **LLM08 (Vector and Embedding Weaknesses)** and **LLM01 (Prompt Injection, especially indirect)** — low priority if the knowledge base is fixed, internally curated, and there's no live web content or user-uploaded documents feeding the model attacker-controlled text; some direct-injection risk from user questions still remains, so not zero. **LLM10 (Unbounded Consumption)** could still apply if there's no rate limiting on an internal tool — worth checking, not assuming.

3. **Timing and target.** Prompt injection manipulates a *live request* at inference time — the model itself is unchanged, but the attacker's text in the current context steers its behavior for that one interaction. Data/model poisoning corrupts the *model or its knowledge base ahead of time* (during training, fine-tuning, or by planting a document into a retrieval corpus), so the bad behavior is baked in and can trigger later without any special text in the live request.

4. Because they're different failure *points* in the pipeline. Prompt injection is about the model being manipulated into producing bad output in the first place. Improper output handling is about what the *application* does with whatever output it gets — even output that wasn't injection-driven at all (e.g., an honest hallucination, or a normal response that happens to contain characters that break a downstream parser) can cause damage if the app doesn't validate/escape it. You can have injection without improper output handling (bad output produced, but safely handled downstream) and improper output handling without injection (clean output, but still unsafely piped into HTML/SQL/shell).

5. The threat map should be **re-run for the changed feature**, not treated as a one-time artifact. The row most likely to flip status is **LLM06 (Excessive Agency)** — adding a `cancel_subscription` tool means the bot can now take a real, consequential, hard-to-reverse action, so that row goes from "not exposed" or "low priority" to "exposed, needs a control" (e.g., a human-confirmation gate, covered in Lesson 7).

</details>

## TL;DR

- The OWASP Top 10 for LLM Applications (OWASP Foundation / OWASP GenAI Security Project, current edition 2025: LLM01:2025–LLM10:2025) is shared vocabulary for the recurring ways LLM features fail or get exploited.
- The ten: **LLM01** Prompt Injection, **LLM02** Sensitive Information Disclosure, **LLM03** Supply Chain Vulnerabilities, **LLM04** Data and Model Poisoning, **LLM05** Improper Output Handling, **LLM06** Excessive Agency, **LLM07** System Prompt Leakage, **LLM08** Vector and Embedding Weaknesses, **LLM09** Misinformation, **LLM10** Unbounded Consumption.
- Use it as a **triage checklist**, not a formal taxonomy — the categories deliberately mix attack techniques, architectural risks, and outcomes.
- For every AI feature, walk all ten and answer: exposed?, worst case?, existing control? A feature that's "yes" on every row hasn't been triaged, it's been rubber-stamped.
- Most features are heavily exposed to two or three items and low-priority on the rest — knowing which is which is what makes AI security work scoped and tractable instead of paralyzing.
- The list changes version to version — treat it as a living reference, re-check the current edition, and re-run your threat map whenever a feature's capabilities (tools, data access) change.
- This lesson is the map; Lessons 3–10 are the terrain — most later lessons correspond directly to one or more numbered items here.
