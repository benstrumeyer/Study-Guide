# MCP & Agent Governance — Least Privilege, Human-Approval Gates & Audit — Rubric

## How to use this

Rate yourself 1–10 on each dimension below, honestly. A 1–3 means you have the vocabulary but not the grip; a 4–7 means you can reason about it but would stumble under pressure; an 8–10 means you could defend the design to a non-technical owner, a regulator, or an engineer poking holes. The dimensions map directly to the guide's ten rungs, so a low score points you to the lesson to re-read. Don't average across dimensions — a 9 on audit discipline and a 2 on PII-in-context is not a 5.5; it's a liability.

---

## Dimension 1 — Agent-as-actor framing (Rung 1)

**1–3 (low):** You talk about the agent as "the AI" and judge it by how capable or smart it is. You can't say what systems it holds credentials to, and when something goes wrong you point at the model. Accountability is vague or absent.

**8–10 (high):** You treat the agent as a named principal in the estate the same way you'd treat a contractor with a badge. You can state exactly what systems it sits over, what scope it has been granted, and who — by name or role — is accountable when it acts. You can deliver the one sentence a non-technical owner must believe without flinching.

Moving up looks like: stop describing what the agent *can do* and start describing what it *is credentialed to touch* and *who answers for it*.

---

## Dimension 2 — Tool taxonomy: read vs sensitive-read vs action (Rung 2)

**1–3 (low):** You lump all tools together or split only "read vs write." You'd let a tool return a participant's name, email, or minor status into the context window because "it doesn't change anything in the database." Caution is allocated by mutation, not by harm potential.

**8–10 (high):** Before building any tool you classify it as safe-read, sensitive-read, or action, and you allocate gate weight in that order. You treat a PII-returning read as just as dangerous as a write — because exposure is harm even without mutation — and you can explain that to a non-technical owner in one sentence.

Moving up looks like: add the classification question ("what category is this tool?") to your tool-design checklist before writing a single line.

---

## Dimension 3 — Least privilege in practice (Rung 3)

**1–3 (low):** You hand the agent broad credentials or the whole API key and rely on the system prompt to keep it in lane. You assume the default service-role scope on AI-generated glue is fine because "the prompt says not to touch payments." You can't draw the capability surface.

**8–10 (high):** You expose only the hand-picked tools a specific job needs; the rest are physically absent from the tool list, not just discouraged. You can justify every exposed tool by name and can sketch the least-privilege capability surface across the estate's major domains — panel data, incentives/payments, survey tools, video/biometric — without looking anything up.

Moving up looks like: audit one agent's tool list and remove everything it doesn't need for its current job; re-add only when a new job requires it.

---

## Dimension 4 — Keeping PII out of model context (Rung 4)

**1–3 (low):** Your read tools return full rows — name, email, date of birth, minor flag — into the context window. You trust the model not to echo or misuse the data. You haven't thought about what happens when that context is logged, cached, or used in a future turn.

**8–10 (high):** Your read tools return IDs and aggregates only. Your action tools assemble participant contact payloads server-side from those IDs at execute-time — the model never sees the PII, only the reference. You can prove this at the architecture level, not just by pointing at a prompt instruction.

Moving up looks like: trace one existing tool's return value and ask "does any personal field cross the model boundary?" — if yes, refactor the return type before the next deployment.

---

## Dimension 5 — The human-approval gate (Rung 5)

**1–3 (low):** Your agent executes destructive or participant-facing actions on its own because "it only does what we told it." Approval is implicit, happens after the fact ("we review the logs"), or can be bypassed in a hurry. You think of the gate as bureaucratic overhead.

**8–10 (high):** Every destructive or participant-facing action stops at a propose→review→approve/decline→execute→audit gate. The proposal is a human-readable summary a non-technical owner can act on in under thirty seconds. Safe aggregate reads flow without friction. You can defend the asymmetry: friction lives where the harm is one-way; speed lives where it isn't.

Moving up looks like: map every action in one agent to "gate required / gate not required" and write down the criterion that drew the line.

---

## Dimension 6 — Confirm-time revalidation and idempotency (Rung 6)

**1–3 (low):** You execute an approved proposal exactly as it was built, trusting that the state it described still holds. You haven't thought about what happens if a participant's eligibility changed between proposal and approval. Re-running an approved action might double-pay or double-send.

**8–10 (high):** At execute-time you revalidate every precondition that was checked at proposal-time — eligibility, status, deduplication — and refuse on drift, forcing a new proposal. Execution is idempotent: an approved action carries a unique key so it cannot fire twice even if the executor is called twice.

Moving up looks like: for one existing action, list the preconditions checked at proposal-time and confirm each is rechecked at execute-time, not just at proposal-time.

---

## Dimension 7 — Rollback paths and proposal lifecycle (Rung 7)

**1–3 (low):** Proposals linger in an open state indefinitely with no expiry. You discover at incident time that a given action had no undo path and start improvising. You treat "rollback" as an ops concern, not a design concern.

**8–10 (high):** Every proposal has a terminal lifecycle: approved, declined, expired, executed, failed, compensated. Before any action is built you plan and record the rollback path — or explicitly name it as one-way and document the compensation procedure (manual refund, support contact, notification) that fires when no undo exists. Stale proposals time out automatically.

Moving up looks like: for one action that has no database undo, write out the compensation procedure before the next time that action is deployed.

---

## Dimension 8 — Audit log discipline (Rung 8)

**1–3 (low):** Some actions execute without writing a record. The agent can modify or delete log entries. There's a "just this once" bypass path for urgent situations. The log stores participant names or emails alongside action records.

**8–10 (high):** Every proposal, human decision, execution, and outcome lands in an append-only log the agent can write to but never update or delete. Entries are keyed by participant ID, not by name or email. No shortcut is ever allowed to skip the log — urgency is not an exception. You can reconstruct a complete action history for any participant from the log alone.

Moving up looks like: find the one path in the current system where an action completes without a log entry and close it before the next review cycle.

---

## Dimension 9 — Leak-safe errors and re-identification (Rung 9)

**1–3 (low):** Your error messages echo back lookup keys and confirm whether a value was found ("participant not found for email X"). Your aggregate reports can narrow to a single person when a cohort is small. Suppression lives only in the system prompt, not in code.

**8–10 (high):** External-facing errors are generic ("request could not be completed"); detail goes only to the append-only audit log. The server enforces minimum cohort sizes and small-cell suppression on every aggregate — not as a prompt instruction but as a code-level check — so no combination of filters can re-identify a single participant, including a minor. You can explain why prompt-only suppression is insufficient.

Moving up looks like: pick one aggregate endpoint and add a server-side cohort-size check that refuses to return results below a threshold, independent of any prompt instruction.

---

## Dimension 10 — Platform-enforced governance (Rung 10)

**1–3 (low):** Each tool re-implements its own safety checks — or quietly omits them. A new AI-generated tool added to the estate can bypass the approval gate, skip the audit log, or skip suppression just by not calling the right functions. Safety is a convention, not a constraint.

**8–10 (high):** The gate, the audit write, and suppression are platform properties enforced by the MCP layer itself. Every tool that registers with the platform inherits these controls automatically. A new AI-generated tool — written by Lovable, Cursor, or Codex — cannot skip them even if it tries. The safe path is the only path.

Moving up looks like: identify one control currently re-implemented per-tool and move it one level up into the platform layer so it applies to all tools without per-tool opt-in.

---

## Dimension 11 — Owner-trust and the non-technical defense (Rungs 1, 5, 10)

**1–3 (low):** You justify the agent's safety in engineering terms — "the tool schema enforces it," "the prompt constrains it" — that a non-technical owner cannot verify and must take on faith. If she asked a regulator to trust the system, she'd have nothing concrete to hand them.

**8–10 (high):** You can hand the owner three concrete, verifiable guarantees she can repeat to a participant, a COPPA auditor, or a board member: the AI never saw personal data, no participant was acted on without a human sign-off, every decision is on the record. Each guarantee maps to a structural control, not a promise.

Moving up looks like: draft the three guarantees in plain English right now; for each, point to the specific structural control that backs it — if you can't point to one, the guarantee isn't real yet.

---

## Dimension 12 — Calibrated friction and cost defense (Rungs 5, 10)

**1–3 (low):** You either gate everything (making the agent so slow it's useless) or gate nothing (making it dangerous). You can't articulate why a specific action deserves a gate and another doesn't. If challenged on the cost of the controls you'd struggle to defend them.

**8–10 (high):** You place heavy friction on one-way participant-facing actions — incentive payments, survey invitations, video session flags — and near-zero friction on aggregate reads that carry no PII. You can defend the controls' cost in business terms: a single leaked minor record, a COPPA fine, or a mis-payment incident costs more than the entire gate infrastructure many times over. Friction is priced, not assumed.

Moving up looks like: for each gate in the system, write one sentence that justifies its friction level relative to the cost of the worst-case incident it prevents.
