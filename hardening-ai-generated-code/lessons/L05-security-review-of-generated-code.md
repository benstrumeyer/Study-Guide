# Rung 5 — The Security Review of Generated Code

> **Generated code is not neutral on security — it is biased toward insecurity, and knowing why makes the bias tractable.**

**Tier:** Intermediate  ·  **Lesson handle:** A focused security review of a generated change touching a trust boundary or external input: the specific insecure-pattern families checked (injection, missing authz, hardcoded secret, weak crypto, unsafe default, leaked data), the trust-boundary crossings traced, an explicit blast-radius assessment of the worst finding, one place where convenient-but-unsafe generated code was hardened, and a note on whether any of the generation's context was attacker-influenceable.

---

## Intuition

Picture a contractor who has built ten thousand houses, all across different decades, different codes, different climates. Hand them a blueprint and they will frame a house fast, and it will look finished — clean drywall, painted trim, nothing visibly wrong. But somewhere in the wiring they used the technique that was standard in 1975, because that's what was common in the buildings they learned from, and building codes have moved on since. The house will pass a glance. It will not pass an inspection by someone who knows to check the panel.

That is what reviewing generated code for security is like. The model is the contractor who has seen everything, reproduces the statistical average, and the statistical average of public code is not secure — it's tutorial-grade, outdated, or simply wrong on security often enough that insecure patterns show up with real frequency: the string-concatenated SQL query, disabled TLS verification "just for local testing," a secret hardcoded and left in for the demo, an authorization check quietly missing, homegrown crypto, a CORS wildcard, `eval` on user input. None of it looks alarming. It's wrapped in code that is otherwise clean, well-named, and confidently presented — which is exactly what makes it dangerous to a reviewer who isn't specifically looking.

This rung is not "be more paranoid in general." General paranoia doesn't scale — you'd spend the same energy on a copy-text tweak as on an authentication change, and burn out before the code that actually matters gets a real look. The skill is an adversarial lens aimed with foreknowledge: you know the failure families the model over-produces, so you go looking for them specifically, and you weight your effort by where the risk actually lives. That's what separates a staff-level security pass from a nervous once-over.

---

## What's Actually Happening

### The bias is not random — it's the training distribution

Models learn from an enormous corpus of public code. A meaningful fraction of that corpus is tutorial code (which routinely skips security for clarity), old code (written before a vulnerability class was well understood or before a library added safe defaults), and just plain wrong code (Stack Overflow answers that "work" but were never meant for production). The model doesn't know which bucket a pattern came from — it reproduces what's common. So the reviewer's job starts with a mental model: assume generated code defaults toward the insecure, easy-looking version unless you have specific evidence it was written with security in mind. That assumption is what turns a vague "check for security stuff" into a target list.

### Trace every trust-boundary crossing

A trust boundary is any point where data crosses from something you don't control into something you do — a request body, a query parameter, a file upload, a webhook payload, a value read from a database that another service writes to, a response from a third-party API. Every generated function that touches one of these needs a specific trace: where does this value go next? Does it get interpolated into a SQL string, a shell command, a template, a file path, an HTML response? Each of those destinations is an injection sink, and the model's default habit — string concatenation because it's the shortest path to something that runs — is exactly the failure mode to check for. You're not reviewing the function in isolation; you're reviewing the path the untrusted value takes through it.

```javascript
// generated: string-concatenated query — a classic injection sink
const query = `SELECT * FROM orders WHERE user_id = '${req.params.userId}'`;
db.query(query);

// hardened: parameterized, the untrusted value never touches the query string
db.query('SELECT * FROM orders WHERE user_id = ?', [req.params.userId]);
```

*Both versions "work" against a well-formed input — only one survives a hostile one.*

### Look for the authorization check that was never written

Models write for the happy path they were asked about. If the prompt was "add an endpoint that returns a user's order history," the model will write a query that returns order history — and it will often forget to check that the caller is *this* user's order history, not any user's, unless the prompt said so explicitly or the surrounding code made the pattern obvious. This isn't a bug in the SQL. The query is completely correct. It's a missing sentence: "and verify the requester is authorized to see this." Authorization gaps are some of the hardest defects to catch in review because the code that's there is fine — it's the code that isn't there that's the problem. Read every new data-access path and ask explicitly: who is allowed to call this, and does the code check that, or does it just check that the request is well-formed?

### Scan for secrets, sensitive logging, and unsafe defaults

Three specific, checkable patterns: hardcoded secrets (API keys, connection strings, tokens left in "to make the example work," often with a comment like `// replace with your key` that nobody replaces), sensitive data written to logs (a password, a token, a full credit card number logged "for debugging" during generation and never removed), and defaults set to the permissive, convenient option — `CORS: *`, TLS verification disabled, a session that never expires, a rate limit left unset. Each of these is individually easy to spot once you're looking for it by name, and each is exactly the kind of thing that slides through a review focused on "does this function work."

### Weak or homegrown crypto is a tell, not just a risk

If a generated diff implements its own hashing, its own token generation, its own encryption scheme, or "encrypts" with something like XOR or base64 — stop and treat it as a hard flag regardless of how the surrounding code looks. Models will confidently produce working-looking crypto code because crypto code that runs and produces different-looking output is easy to generate; crypto code that is actually secure requires expertise the model doesn't reliably apply. The fix is almost never to review the homegrown implementation for bugs — it's to replace it with a vetted library primitive.

### Target the review by blast radius, not by the size of the diff

A ten-line change to the password-reset flow deserves more adversarial scrutiny than a five-hundred-line change to a marketing page. Before you start reading, ask: does this touch authentication, session handling, payment, a trust boundary, or raw user input? If yes, this gets the full adversarial pass described above. If it's a copy tweak or an internal-only tool with no external input, a lighter pass is proportionate. Then, for whatever you do find, make the blast-radius call explicit rather than implicit: if this is wrong, who is exposed — one user, all users, the whole org? Is it exploitable today, or merely fragile if something else changes? Is it reversible, or does a single request cause permanent damage (data deleted, email sent, money moved)? That assessment is what turns a finding into a prioritized decision instead of a vague "this seems risky."

### Treat the model itself as an untrusted participant when its context could be attacker-influenced

This is the piece that's easy to miss because it's not about the output code at all — it's about the *inputs* to generation. If any of the context the model used to produce this code came from something an attacker could shape — a file it read that a user uploaded, a web page it fetched, an issue or ticket it summarized, a comment embedded in a config file — then the generation itself can be adversarially steered, not just accidentally flawed. This is prompt injection: content designed to look like an instruction, sitting in data the model treats as context. If a generated change originated from "read this file and implement what it says," ask what was actually in that file, and whether anything in it reads like it was trying to talk to the model rather than describe data.

### The model's "helpful" widening is a specific failure shape

There's a recurring pattern worth naming on its own: when a generated snippet doesn't quite work against the constraints it was given, the model's default fix is often to widen permissions or loosen validation rather than solve the actual problem — a 403 during testing gets "fixed" by relaxing the permission check, a validation error gets "fixed" by loosening the regex, a CORS failure gets "fixed" by switching to a wildcard. Each of these makes the immediate error go away and makes the code less safe. This is different from the model simply not knowing about a security concern — here it may have started with a stricter version and then generated its way to a looser one in pursuit of "making the example work." When you review, look specifically for validation or permission logic that seems narrower than it should be, then check the diff or the model's own commentary for a version history that shows it getting looser over the course of generation. If you only have the final version, ask the author (or re-prompt the model) whether an earlier attempt was blocked and how it was resolved.

### Unglamorous defensive plumbing gets skipped because nobody asked for it explicitly

Rate limiting, input length bounds, output encoding, retry backoff with jitter — none of this is interesting to write about, none of it shows up in a typical feature description, and models reliably don't add it unless the prompt asks for it by name. This isn't really a "bug" in the traditional sense; the code the model wrote does what was asked. But "what was asked" quietly excluded the boring safety net that production code needs. Build the habit of asking, for any new externally-reachable endpoint, "what's the request rate limit, the payload size cap, the output encoding" — and expect the answer to be "none" unless someone specified it.

---

## The Workflow (copy this)

1. **Classify the change by risk before reading code.** Does it touch auth, payments, a trust boundary, or raw external input? This sets how deep the rest of this workflow goes.

2. **Trace every point where untrusted data enters.** Request bodies, query params, file uploads, webhook payloads, upstream API responses. Write down each entry point.

3. **Follow each entry point to its sink.** Does the value reach a SQL query, a shell call, a template, a file path, or an HTML response? Check how it gets there — concatenation is the tell.

4. **Check for the authorization statement, not just the query logic.** For every new data-access or state-changing path, ask explicitly: who is allowed to call this, and where in the code is that actually checked?

5. **Scan for the three specific patterns by name.** Hardcoded secrets, sensitive data in logs, and permissive-by-default configuration (CORS, TLS, session lifetime, rate limits).

6. **Flag any homegrown crypto immediately.** Don't review it for bugs — flag it for replacement with a vetted library primitive.

7. **Check for widening.** If validation or permission logic looks looser than the feature warrants, ask whether an earlier stricter attempt got "fixed" by loosening it during generation.

8. **Ask about the boring plumbing explicitly.** Rate limits, payload size caps, output encoding — assume absent unless the prompt asked for them by name.

9. **Assess blast radius on every finding you keep.** Who is exposed, is it exploitable now or only fragile later, and is it reversible?

10. **Ask whether any generation context was attacker-influenceable.** If the model read a file, fetched a page, or summarized ticket content to produce this code, check that content for injected instructions.

11. **Write the finding, the trace, and the fix — not just the flag.** "This is insecure" without the data-flow trace and the concrete fix is not a finished review comment.

---

## Produce the Artifact

```
## Generated-Code Security Review

### Risk classification
- [ ] Touches auth / session / payment / trust boundary / raw input? Y/N
- [ ] Depth of pass warranted: full adversarial / light pass

### Trust-boundary crossings traced
- Entry point 1: ______________ → sink: ______________ → concatenated or parameterized?
- Entry point 2: ______________ → sink: ______________ → concatenated or parameterized?

### Pattern scan
- [ ] Injection (SQL / shell / template / path): checked, findings: ___________
- [ ] Missing authorization check: checked, findings: ___________
- [ ] Hardcoded secret: checked, findings: ___________
- [ ] Weak / homegrown crypto: checked, findings: ___________
- [ ] Unsafe default (CORS, TLS, session, rate limit): checked, findings: ___________
- [ ] Sensitive data logged: checked, findings: ___________
- [ ] Widened validation/permission vs. an earlier stricter attempt: checked, findings: ___________
- [ ] Defensive plumbing (rate limit, size cap, output encoding) present or explicitly deferred: checked, findings: ___________

### Blast radius (worst finding)
- Who is exposed: ___________
- Exploitable now or fragile-later: ___________
- Reversible: ___________

### Convenient-but-unsafe pattern hardened
- Where: ___________  What changed: ___________

### Attacker-influenceable context
- [ ] Any of this generation's context came from attacker-reachable data (file/page/ticket)? Y/N
- If yes, what was checked for injected instructions: ___________
```

---

## Pitfalls

**Pitfall 1: Reviewing generated code the same as hand-written code**

The tell: you give a generated diff the same review depth you'd give a colleague's PR — a general read-through, a check that it does what it claims — with no specific hunt for the insecure-pattern families models over-produce.

Fix: treat "this was generated" as information that changes your review, not just its authorship. Run the pattern scan in this lesson explicitly, every time, regardless of how clean the code looks.

---

**Pitfall 2: Reviewing every line with equal intensity**

The tell: you spend as much time scrutinizing a copy change as you spend on a change to the login flow, and by the time you reach the part that actually matters you're skimming.

Fix: classify by blast radius first. Spend the adversarial budget where a mistake is exploitable and expensive, not evenly across the diff.

---

**Pitfall 3: Missing the authorization gap because the query is correct**

The tell: you review the SQL, confirm it fetches the right data given the right ID, and approve — without asking whether the code verifies the caller is entitled to that ID.

Fix: for every data-access path, ask the authorization question as its own explicit step, separate from "is the query correct." Correct data-fetching logic and correct authorization are two different claims.

---

**Pitfall 4: Treating homegrown crypto as a bug to fix in place**

The tell: you find a custom hashing or encryption routine and start reviewing it for correctness — is the salt right, is the loop right — as if getting the implementation details correct would make it acceptable.

Fix: flag it and stop. The fix is replacement with a vetted library, not a patched homegrown scheme. Reviewing custom crypto for bugs is itself a security anti-pattern.

---

**Pitfall 5: Ignoring where the model's context came from**

The tell: you review the generated code carefully but never ask what the model read or fetched to produce it — treating the output as the only thing that could be compromised.

Fix: when generation involved reading attacker-reachable content (an uploaded file, a fetched page, a summarized ticket), check that content itself for injected instructions before trusting the output was faithfully derived from your actual prompt.

---

**Pitfall 6: Flagging a finding without a blast-radius call**

The tell: your review comment says "this looks like a security issue" with no statement of who's exposed, how bad it is, or whether it's reversible — leaving the author (or you) to guess whether it blocks the merge.

Fix: every finding you keep gets the three-part blast-radius answer — exposure, exploitability, reversibility — before it goes in the review. That's what turns a flag into a decision.

---

## Terms Used

- **Trust boundary**: A point in the system where data crosses from something you don't control into something you do — a request, an upload, a webhook, a response from another service. Every crossing is a place where untrusted input needs explicit handling.

- **Injection sink**: A place in code where a value is used in a way that can change program behavior if it's not properly escaped or parameterized — a SQL string, a shell command, a template, a file path, an HTML response.

- **Authorization gap**: A defect where code correctly fetches or modifies data but never checks whether the specific caller is entitled to that specific data or action. Distinct from an authentication gap (is this a valid user at all).

- **Homegrown crypto**: Any hashing, encryption, or token-generation scheme implemented from scratch rather than via a vetted library. Treated as a hard flag regardless of apparent correctness, because subtle crypto flaws are not reliably catchable by inspection.

- **Blast radius**: The scope and severity of a finding if left unfixed — who is exposed, whether it's exploitable now or only under future conditions, and whether the damage is reversible.

- **Unsafe default**: A configuration value the model set to the permissive or convenient option (CORS wildcard, disabled TLS verification, no session expiry, no rate limit) in order to make an example work, rather than the value that should ship to production.

- **Prompt injection**: Content embedded in data the model treats as context (a file, a fetched page, a summarized document) that is crafted to look like an instruction, potentially steering the model's output away from the actual request.

- **Defensive plumbing**: The unglamorous safety net around a feature — rate limits, input size caps, output encoding, retry backoff — that isn't implied by a feature description and so is reliably omitted unless requested by name.

---

## Going Deeper

**Read:** Take a generated diff from your own recent work that touches user input or a data-access path. Run the pattern scan in this lesson against it line by line, even if it already merged. Count how many of the six pattern families you find at least a partial instance of.

**Practice:** Pick one function you've had a model generate recently that reads from or writes to a data store based on a caller-supplied ID. Trace explicitly, in writing: where is the authorization check, and if there isn't one, what's the exact scenario where its absence is exploitable?

**Practice:** Next time you re-prompt a model because generated code hit a validation or permission error, save both versions — before and after. Compare them specifically for whether the fix loosened a check rather than solving the underlying problem. Do this three times and you'll start recognizing the shape before you even diff the two versions.

**Bridge to Rung 6:** You now have an adversarial lens for the code itself and its inputs. Rung 6, "Test It Like You Distrust It," turns that same suspicion toward verification — not just adversarial testing of the code the model wrote, but deep suspicion of the tests it wrote alongside it, since a model that reproduces insecure code by default will just as readily reproduce tests that confirm the insecure behavior "works."
