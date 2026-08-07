# Output Is Untrusted Input
> An LLM's output is untrusted input to whatever consumes it next — and everything the model reads is text an attacker may have shaped.

**Tier:** 1/10 - Beginner — Output Is Untrusted Input | **Lesson handle:** `output-is-untrusted-input`

## Intuition

You already know this rule from somewhere else: never trust user input. Every web developer learns it early — a form field, a URL parameter, an uploaded file, all of it is hostile until proven otherwise. You sanitize it, validate it, escape it, before it touches a database query, a shell command, or a page render.

Now do something uncomfortable: point that same suspicion at your LLM.

Not because the model is malicious. It isn't trying to hurt you. But it is a text-completion engine sitting between two things you don't fully control: the input (which may contain more than what your user typed — it may contain text scraped from a webpage, pulled from a document, or returned by a tool call) and the output (which your code is about to treat as trustworthy because, well, "your own AI" said it). That instinct — *my model, my rules, my output* — is exactly the gap attackers walk through.

The mental shift this lesson asks you to make is small to say and hard to internalize: **the LLM is not a trusted component of your system. It is a text transformer sitting in the middle of your trust boundary, and its output needs the same skepticism you'd give a text box on a public form.**

Once that clicks, a dozen things you may have built carelessly — piping model output straight into a database query, an email, a shell command, raw HTML — start looking exactly as dangerous as they are.

## What's actually happening

Traditional application security draws a clean line: there's your code (trusted) and there's the outside world (untrusted). Input comes from the outside world, crosses the boundary, and you validate it before it does anything dangerous. Output is something *you* generate, so it's presumed safe.

An LLM breaks this picture in two ways at once.

**First: the model's input is not just "what the user typed."** A modern LLM feature typically assembles a prompt from many sources — the system prompt you wrote, the user's message, retrieved documents (RAG), the contents of a webpage the model was asked to summarize, the output of a previous tool call, a file the user uploaded. Every one of those is text, and text is the model's only sense organ. It cannot tell the difference between "instructions from my developer" and "instructions embedded in a PDF I was asked to read" — both arrive as tokens in the same context window. This is the seed of prompt injection (covered in Lesson 3), but you don't need to understand injection yet to get today's point: if any upstream source is attacker-influenceable, the model's *behavior* is attacker-influenceable, and therefore so is its *output*.

**Second — and this is the part beginners skip — the model's output is not "your code."** It feels like your code, because you wrote the prompt and you're proud of the feature. But structurally, an LLM's output is generated content, shaped by a stochastic process, potentially steered by adversarial input the model absorbed upstream. When that output goes on to become a SQL WHERE clause, a shell command, an HTML fragment rendered in a browser, a URL that gets fetched, or an argument passed to some other tool — you have taken text with all the trust properties of user input and fed it into a sink as if it were code you wrote.

Put the two together and you get the real shape of the problem: **the LLM is a pass-through, not a trust boundary.** Untrusted text goes in (from users, documents, webpages, tools). Untrusted text comes out. The model transforms it, summarizes it, maybe adds helpful formatting — but transformation is not sanitization. A prompt injection payload hidden in a scraped webpage can survive being "processed" by the model and come out the other side as an instruction, a script tag, or a malicious argument, dressed up in the model's normal conversational voice so it doesn't even look suspicious.

This reframing is the foundation the rest of this guide builds on. Every later lesson — schema enforcement, grounding, PII screening, tool-use bounding, rate limits, logging — is a specific technique for handling *some* consequence of this one fact. If you don't internalize this lesson, every later control will feel like an arbitrary rule instead of the obvious consequence it actually is.

```mermaid
flowchart LR
    U[User message] --> M
    D[Retrieved documents / RAG] --> M
    W[Scraped webpage] --> M
    T[Tool / API response] --> M
    M[LLM] --> O[Model output]
    O --> S1[Database query]
    O --> S2[HTML rendered in browser]
    O --> S3[Shell / tool call]
    O --> S4[Email / message sent]
    style M fill:#f9f9f9,stroke:#333
    style O fill:#f9f9f9,stroke:#333
```

**Every arrow into the model and every arrow out of it crosses a trust boundary — the model itself trusts none of it, so neither should your code.**

> **Common misconception:** "I control the system prompt, so my LLM feature is trustworthy." The system prompt is one input among several. If the model also reads a webpage, a user-uploaded file, a database record someone else wrote, or a prior tool result, any of those can carry instructions or payloads that shape the output — regardless of how careful your system prompt is. Trusting the *feature* because you trust *one* of its inputs is the mistake this lesson exists to correct.

## The workflow (copy this)

A practical way to apply this lesson to any LLM feature you're about to build or review:

1. **List every input source.** Not just "the user's message" — also RAG chunks, tool outputs, uploaded files, scraped content, memory/history from previous turns, and anything another user or system wrote that ends up in context.
2. **Mark each source trusted or untrusted.** Trusted usually means: written by you (your own system prompt, your own code) and not derived from any external or user-controllable data at any point in its history. Almost everything else is untrusted, including things that feel internal — a database field a user filled in six months ago is untrusted the same way a live form submission is.
3. **List every sink the model's output reaches.** Rendered HTML, a database query, a shell/subprocess call, a tool-call argument, an outbound HTTP request/URL, a file write, an email or notification sent to someone, another LLM call (yes, model-to-model is a sink too).
4. **For each sink, ask: what happens if the model's output is adversarial text instead of the well-behaved text I'm imagining?** Not "could the model be tricked" (that's Lesson 3) — just, mechanically, what does this sink do with arbitrary attacker-chosen text. A sink that executes, renders, or queries raw text is dangerous by construction, independent of how good your prompt is.
5. **Note which sinks currently have zero validation between "model said it" and "system acted on it."** That list is your real backlog — later lessons in this guide (4, 6, 7) hand you the specific control for each sink family.

You don't have to fix anything at this stage. The workflow's job is to make the trust boundary visible, because right now, for most teams, it's invisible — everything just looks like "the AI feature."

## Produce the artifact

Build a **trust boundary map** for one real (or realistic) LLM feature — an internal chatbot, a support-ticket summarizer, a code-review assistant, whatever you're closest to. Use a table:

| Element | Type (source / sink) | Trusted? | Why | Consumes model output how? |
|---|---|---|---|---|
| System prompt | source | Trusted | Written by your team, static | — |
| User chat message | source | Untrusted | Anyone typing can shape it | — |
| Retrieved doc chunk (RAG) | source | Untrusted | Could contain injected instructions | — |
| Scraped competitor webpage | source | Untrusted | Attacker-controllable if the page is public | — |
| Rendered chat bubble (HTML) | sink | — | — | Raw text or markdown → HTML |
| "Run this SQL" tool call | sink | — | — | Model-generated string → query execution |
| Outbound email draft | sink | — | — | Model text → sent to a real recipient |

Fill this in for your own feature — at minimum 3 sources and 3 sinks, real ones from your system, not hypotheticals. For every sink, write one sentence: "if the model's output here were adversarial, the worst plausible outcome is ___." You are not fixing anything yet — you're making the invisible boundary visible, which is the entire point of this lesson. Keep this table; later lessons (4, 6, 7) will ask you to attach a specific control to each row.

## Pitfalls

- **Treating "it's my own model" as a trust signal.** The model isn't the trust boundary — its *inputs* are. A well-behaved model faithfully processing attacker-controlled input still produces attacker-influenced output.
- **Only worrying about the first hop.** Teams often lock down the direct user-facing chat input, then forget that a RAG pipeline, a webpage-summarization tool, or a "read this uploaded file" feature is *also* a way for adversarial text to enter the model's context — with no chat UI in sight to make it feel risky.
- **Confusing "the model refused a bad request" with "the output is safe."** Refusal behavior is about the model declining to *comply* with something. It says nothing about whether text the model *did* produce is safe to hand to a downstream sink — those are separate concerns.
- **Assuming formatting equals sanitization.** Markdown, JSON-looking output, or a friendly conversational tone can make dangerous content *look* clean. None of that is validation; it's just style.
- **Stopping at "text in, text out" and forgetting tool calls.** If your LLM feature can call tools, the model's output *is* the tool-call arguments. This is the highest-stakes version of this lesson and gets its own full treatment in Lesson 7 — but the root cause is identical: output you didn't validate, driving an action.
- **Doing this exercise once and considering it done.** New sources and sinks get added every time a feature grows (a new tool, a new data source, a new integration). The map goes stale the moment nobody's watching it.

## Terms used

- **Trust boundary** — the line in a system where data changes from "must be treated as potentially hostile" to "can be relied on as safe." Crossing it is where validation belongs.
- **Source** — anything that puts text into the model's context: user messages, retrieved documents, tool outputs, uploaded files, prior conversation history.
- **Sink** — anything that consumes the model's output and does something with it: rendering, querying, executing, sending, calling another system.
- **Prompt injection** (forward reference, full treatment in Lesson 3) — an attack where instructions embedded in untrusted input override or manipulate the model's intended behavior.
- **Indirect input** — text the model reads that didn't come directly from the current user, e.g. a webpage, a document, a database record, or a tool's return value. Just as capable of shaping output as anything the user typed directly.
- **Sanitization** — deliberately transforming or restricting data before it reaches a sink, to prevent misuse (as opposed to just formatting or reformatting it).

## Going deeper

The OWASP Top 10 for LLM Applications (OWASP Foundation) frames several of its top risk categories around exactly this boundary problem — most directly LLM01 (Prompt Injection) and LLM05 (Improper Output Handling), which is the OWASP category most precisely aligned with this lesson's core claim: that LLM output must be validated before being passed to downstream components, the same as any other untrusted input. Lesson 2 in this guide walks the full OWASP list as shared vocabulary; if you want the source document itself, it's worth reading directly rather than relying on secondhand summaries, since it's actively maintained and specific wording matters when you're citing it in design reviews.

Beyond OWASP, the general software-security concept this lesson borrows from is **taint tracking** — the idea, much older than LLMs, of tracking whether a piece of data descends from an untrusted source as it flows through a system, so that sinks can refuse "tainted" data unless it's been explicitly cleaned. You don't need tooling to apply the idea today; the artifact above is taint tracking done by hand, one feature at a time.

## Check yourself

<details>
<summary>Q1. A teammate says: "Our LLM feature is safe because we wrote the system prompt ourselves and reviewed it carefully." What's the flaw in that reasoning?</summary>

<b>Answers</b>

The system prompt being trustworthy doesn't make the *feature* trustworthy — it only covers one input source. If the feature also reads user messages, retrieved documents, scraped pages, or tool outputs, any of those can carry adversarial text that shapes the model's output regardless of how careful the system prompt is. Trust has to be evaluated per source, not assumed for the whole system because one source is clean.
</details>

<details>
<summary>Q2. Why is "the model refused to do the bad thing" not the same as "the output is safe to use downstream"?</summary>

<b>Answers</b>

Refusal is about whether the model complies with an instruction. Output safety is about whether the text the model *did* produce is safe for whatever sink consumes it next (HTML render, SQL query, shell call, etc.). A model can comply with a perfectly reasonable-sounding request and still produce output that's dangerous once it reaches an unvalidated sink — the two questions are independent.
</details>

<details>
<summary>Q3. Give an example of an "indirect" input source (not the user's direct chat message) that could still let an attacker influence model output.</summary>

<b>Answers</b>

Any of: a webpage the model is asked to summarize, a document retrieved via RAG, the return value of a tool call, an uploaded file, or conversation history/memory that includes previously untrusted content. All of these become part of the model's context the same way the user's message does, and the model can't structurally distinguish "developer instruction" from "text embedded in retrieved content."
</details>

<details>
<summary>Q4. What is a "sink" in this lesson's vocabulary, and why does it matter more than "is the model trustworthy"?</summary>

<b>Answers</b>

A sink is anything that consumes the model's output and acts on it — rendering HTML, executing a query, calling a tool, sending a message, writing a file. It matters more than model trustworthiness because the danger is mechanical: a sink that executes or renders raw text is dangerous for *any* text it receives, including well-intentioned model output that happens to be shaped by upstream adversarial input. The fix lives at the sink (validation before use), not in trusting the source more.
</details>

<details>
<summary>Q5. Why does building a trust boundary map once, and never revisiting it, undermine the whole exercise?</summary>

<b>Answers</b>

Features grow — new tools, new data sources, new integrations get added over time, each one potentially introducing a new untrusted source or a new unvalidated sink. A map built once reflects the system as it was at that moment; without revisiting it, new sources/sinks go unreviewed and the invisible-boundary problem this lesson is meant to fix quietly comes back.
</details>

## TL;DR

- An LLM is not a trust boundary — it's a pass-through that transforms untrusted input into output that is *also* untrusted.
- Sources include more than the user's direct message: RAG chunks, scraped pages, tool outputs, uploaded files, and history — all attacker-influenceable.
- Sinks are anything that acts on model output: rendered HTML, SQL, shell/tool calls, outbound messages, another LLM call.
- "My model" or "my system prompt" is not a trust signal for the whole feature — trust is per-source, not global.
- Refusal behavior (the model declining a bad request) is unrelated to output safety (whether produced text is safe for a downstream sink).
- The practical move: map every source and sink for a feature, mark trust, and note which sinks have zero validation today — that's your real risk backlog.
- This lesson is the foundation for the rest of the guide: schema enforcement, grounding, PII screening, tool bounding, and logging are all specific answers to "what do I do about untrusted output at this sink."
- Revisit the map whenever a feature gains a new data source, tool, or integration — it goes stale fast.
