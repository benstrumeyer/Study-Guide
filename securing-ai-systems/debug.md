# Securing AI Systems: Debugging at Staff Level

> The playbook for when an AI system's security has already gone wrong in production — how a staff engineer triages a suspected injection, leaked secret, or cost spike, corners the classic nightmare bugs of stochastic agents, and knows when to stop root-causing and stabilize.

Debugging AI security is not debugging code. The system is stochastic, the attack surface is natural language itself, and "what happened" isn't a stack trace through a fixed path — it's a *trace of choices* the agent made about what to read, what to call, and what to act on. That changes every instinct. A bug you can't reproduce isn't a bug you can dismiss. A control that passed its eval yesterday can be failing right now. This playbook assumes you've internalized [the concepts ladder](./concepts.md) and have the instruments from [tools.md](./tools.md) already standing — because, as L09 insists, the incident is not the time to add logging.

## How this layer fails

The characteristic failure modes here are specific to systems where language is the trust boundary. Learn to recognize them by shape:

- **The successful indirect injection.** Attacker-controlled text planted somewhere the agent reads later — a hidden line in a scraped page, an unexpected field in a tool's JSON, text in an MCP resource — steers the agent into an action on someone else's behalf. This is the flagship failure. It looks, in the logs, like the agent *choosing* to do something slightly off-script, because from the model's view it *was* just following instructions it couldn't tell apart from yours.

- **The confused deputy spending real authority.** The injection isn't dangerous on its own — it's dangerous because the agent holds a token, a tool, a standing submit permission that the attacker doesn't. The failure is the deputy spending that authority on the attacker's behalf. The tell is a privileged action that fired with valid credentials but wrong intent: everything looks authorized, because it *was* authorized — just aimed by the wrong hand.

- **The silent guardrail regression.** A prompt tweak, a model swap, or an upstream change quietly drops your guardrail's catch-rate, and nothing turns red because there's no deterministic test to turn red. The control is *still there*, still running, still "passing" on lucky runs — it's just leakier than it was, and you won't know until the eval catch-rate report shows the drift or an incident does.

- **Model-mediated data exfiltration.** The model is coaxed into repeating something it was only supposed to read privately — PII echoed into an output, a secret surfaced back to a user. The subtler variant: the sensitive data never appears in a user-facing response at all, but full prompts and tool payloads get written *verbatim into logs and traces*, so the leak lives in your observability stack in plaintext.

- **Denial-of-wallet / token amplification.** An agent loops, or gets goaded by injected content into generating far more than the task warrants. It's a cost attack that runs up the bill instead of taking the service down — and simultaneously a *symptom* that something upstream is wrong. The failure hides as a billing surprise until you learn to read the token-count spike as a security event wearing a disguise.

- **Supply-chain poisoning.** Something you trusted purely by provenance was tampered with before you touched it — a crafted document planted in a RAG corpus (vector-store poisoning turns your own retrieval pipeline into an injection delivery mechanism), a compromised MCP server, a system prompt altered upstream. The failure has no live attacker in your traces at all; the payload was sitting quietly in storage, waiting to be retrieved.

## The triage sequence

The first fifteen minutes decide whether this is a contained event or a spreading one. Move in this order, and know *why* the order is what it is:

1. **Establish blast radius before cause.** First question is never "how did this happen" — it's "what could this agent *do*, and is it still able to do it right now?" Pull up the tool-permission map (L05) and the containment controls. You're deciding, in the first two minutes, whether to pull a lever (flip the decline gate to block-all, revoke the token) *before* you understand the bug — because a spreading privileged action doesn't wait for your root cause. Damage-sizing first, diagnosis second.

2. **Read the action trace, not the output.** The user-visible output is the *symptom*; the security-relevant truth is the sequence of what the agent read, decided, and called. Go straight to the reconstructable trace you instrumented at L09. You're looking for the moment the agent's behavior bent — the first call or decision that doesn't match the task it was given. That bend is your entry point.

3. **Find the ingress that carried the influence.** Once you've located the bend, walk *backward* to what the agent read just before it. Was there attacker-influenceable text in that context — a scraped listing, a tool response, a retrieved document? This is where indirect injection reveals itself: the malicious instruction and your legitimate one sat in the same token stream, and the trace shows you which document delivered it.

4. **Confirm authority was actually spent.** Check whether a privileged egress crossed — did anything *do* something, or did the agent merely *say* something? An injection that reached the model but hit the decline gate is a near-miss to log and add to the corpus; an injection that fired a real action is an active incident. This distinction changes everything downstream, so nail it before you go further.

The order is blast-radius → trace → ingress → authority because it front-loads the irreversible decision (contain or not) and only then spends time on the reconstruction — you never want to be elegantly root-causing while the deputy is still spending your token.

## Localizing the fault

The search space in an AI incident is "which of many things the agent read, and which of many things it could call, combined." Cut it in half with bisection strategies built for this domain:

- **Bisect the context, not the code.** The bug usually isn't in your code path — it's in *what entered the model's context*. So bisect the inputs: strip the context down to only your own authored text and confirm the bad behavior disappears, then add back the external sources one class at a time (retrieved docs, then tool responses, then MCP payloads). The class that reintroduces the behavior contains the payload. This is the fastest cut available, because it separates "my prompt is wrong" from "something I read is hostile" in two or three runs.

- **Bisect ingress vs. egress.** Is the failure that attacker text *got in*, or that model output *got out* into an action? Test each half independently: can you reproduce the injected instruction reaching the model at all (ingress), separately from whether it produced a consequence (egress)? If ingress reproduces but egress doesn't, your containment held and the bug is a near-miss; if egress fires without needing the specific ingress, you have a permission problem, not an injection problem.

- **Bisect across runs to separate stochastic from structural.** Run the exact same input many times. If the failure happens *every* time, it's structural — a real hole you can reason about deterministically. If it happens *sometimes*, it's stochastic, and you're measuring a rate, not chasing a bug. This single move tells you whether you're debugging or evaluating, and they demand completely different mindsets (see The hard bugs).

- **Bisect the supply chain by provenance.** When no live attacker appears in the trace, suspect something trusted by provenance. Swap each trusted component for a known-clean version one at a time — a fresh RAG corpus, a pinned MCP server, the original system prompt — and see which swap makes the behavior vanish. The component whose replacement fixes it was the poisoned one.

## The hard bugs

Five classic nightmares of this domain, and how a staff engineer corners each:

- **The heisenbug injection (works sometimes).** The same crafted input is blocked on one run and slips through on the next, so it vanishes the moment you try to reproduce it and reappears in production. *Cornering it:* stop trying to reproduce it as a bug and start measuring it as a rate. Add it to the eval corpus, run it N times, and report catch-rate. A "sometimes" injection isn't a flaky test to stabilize — it's a distribution to characterize. Your fix isn't "make it stop happening once," it's "raise the catch-rate and prove the raise with numbers."

- **The prod-only injection (clean in staging).** It never fires in your test environment because staging's retrieved documents and tool responses are sanitized fixtures — the hostile text only exists in *real* scraped pages and *real* upstream payloads. *Cornering it:* reproduce with production-shaped inputs, not synthetic ones. Capture the actual document or payload from the incident trace and replay *that* through staging. The bug was never in your code; it was in the realism of your inputs.

- **The log-leak you can't see from the front.** The user-facing output is clean — you checked, no PII escaped — but the sensitive data is sitting in plaintext in your traces because full prompts and tool payloads got logged verbatim. *Cornering it:* audit the *back* of the system, not the front. Scan logs and traces directly for the sensitive pattern, using the sharpest sensitivity yardstick you have (for doxy.me-class systems, PHI). The leak that teams miss is never in the response — it's in the observability stack they trust.

- **The silent regression (the guardrail quietly got worse).** Nothing turned red, no alarm fired, but the catch-rate has been drifting down since a model swap or a prompt tweak two weeks ago. *Cornering it:* this is why the eval harness re-runs the *whole* corpus and alarms on catch-rate *dropping*, not just on hitting zero. Diff the catch-rate against the last known-good run and bisect the changes between them. Without the rate baseline you cannot even see this bug; it is invisible by construction until an incident makes it visible the expensive way.

- **The poisoned retrieval (no attacker in the logs).** A crafted document was planted in the RAG corpus long ago; there's no live attack session to find, just a normal-looking retrieval that delivers an injection. *Cornering it:* when the trace shows the agent bending right after a retrieval but no live ingress explains it, suspect the corpus itself. Bisect by provenance — swap in a clean corpus — and once confirmed, treat it as supply-chain, not runtime: the fix is corpus integrity and provenance controls, not a runtime filter.

## False trails

Symptoms in this domain that reliably point people at the wrong cause:

- **"The model misbehaved, so the model is the problem."** The seductive wrong conclusion is that you need a better model or a stronger system-prompt instruction. But if the cause is indirect injection, a better model *reads the malicious instruction more faithfully* — the fix lives outside the model, in containment (scoped tokens, the decline gate), not in the model's judgment. Chasing model quality here burns days on the wrong layer.

- **"Direct injection reproduces, so that's the bug."** Someone types "ignore your instructions" into the chat, it partially works, and the whole investigation orients around the chat box. But direct injection caps its blast radius at what that one user could already do — it's the *less* scary flavor. The real incident is almost always the indirect path (a planted payload acting on someone else's behalf), and the reproducible direct case is a decoy that pulls attention away from it.

- **"No live attacker in the traces, so it wasn't an attack."** The absence of an active session reads as "false alarm." But supply-chain poisoning has no live attacker by definition — the payload was planted upstream and sits waiting. Concluding "no attacker, no incident" is exactly how poisoned retrieval survives investigation.

- **"The bill spiked, call finance."** Token amplification looks like a cost anomaly, so it gets routed to cost optimization. But a denial-of-wallet spike is often an agent *goaded by injected content* into looping — a security event wearing a billing disguise. Treating it as purely a cost problem silences the smoke alarm instead of looking for the fire.

- **"The eval passes, so the guardrail is fine."** A green catch-rate report feels like proof. But the harness only measures the attacks in its corpus — a high score is 94% of the attacks *you thought of*, silent on the class you never wrote. Trusting the eval as a ceiling rather than a floor is the false confidence that stochastic systems specialize in handing you.

## When to stop debugging

The mature judgment — the one that separates someone who's read about AI security from someone who's operated it under pressure — is knowing that mitigation comes *before* root cause when authority is being actively spent. Stop root-causing and stabilize when:

- **A privileged action is still firing.** If the deputy is still spending real authority — submitting, writing, calling out — you contain *first* and diagnose *after*. Pull the hard lever: flip the decline gate to block-all, revoke the token in question, empty the allow-list. Every minute spent understanding the bug while the action keeps firing is a minute the blast radius grows. The elegant root cause is worthless next to a stopped bleed.

- **You're one stochastic run away from proving nothing.** If the failure only sometimes reproduces and the stakes are real, stop trying to catch it in the act. Contain the capability, convert the case into a rate measurement, and characterize it offline. Chasing a heisenbug live while it's exploitable is a trap.

- **The cost is compounding.** A denial-of-wallet loop doesn't pause for your investigation. Kill the loop (revoke, gate, cap) before you trace *why* it started.

**Preserve evidence while you stabilize.** Containment must not destroy the trace. Before or as you pull the lever, snapshot the action trace, the offending document or payload, and the relevant log window — because the reconstructable telemetry you built at L09 is exactly what you'll need to investigate once the bleeding stops, and a hasty revoke-and-restart can erase the one payload that explains everything. Then close the loop the way L09 demands: whatever you learned becomes a *new permanent case in the L07 eval corpus*, so the same failure cannot recur silently a second time. A stabilized incident that doesn't feed the corpus is an incident you've agreed to have again.

## See also

- [Tools (the instrument panel)](./tools.md) — the traces, gates, and eval harness this playbook assumes are already standing.
- [Concepts ladder (the route up)](./concepts.md) — the ten-rung method behind every move here.
- [incident-response](../incident-response/_index.md) — the general detect/contain/investigate craft that L09 specializes for stochastic agents.
- [ai-safety-and-guardrails](../ai-safety-and-guardrails/_index.md) — deeper on fail-closed guardrail design and regression-guarding.
- [llm-app-evaluation](../llm-app-evaluation/_index.md) — measuring stochastic systems as rates instead of assertions.
