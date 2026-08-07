# Rubric — Production Access Discipline

Ten levels, matched to the ten rungs. Each level states what you can do unaided, what you cannot yet do, and the sharp behavioural observable — the thing someone watching you work would actually see. Levels 1-5 are about following a regime competently. Levels 6-10 are about designing one that other people follow.

Companion files: [concepts](./concepts.md), [dictionary](./dictionary.md), [tools](./tools.md), [debug](./debug.md), [high-level lesson](./high-level-lesson.md).

---

## Level 1 — Knows production is a boundary

**Can, unaided:** Distinguish source, build artifact, and running system, and say why only the last one holds real risk. List the paths that currently exist from a personal machine to a live system.

**Cannot yet:** Judge which of those paths are dangerous, or reduce them.

**Observable:** When asked "how do you get to prod?", answers with a concrete list of mechanisms rather than "I just have access."

---

## Level 2 — Names the red flags out loud

**Can, unaided:** Identify SSH-into-prod, laptop-resident prod DB credentials, shared admin accounts, long-lived tokens, prod values in a local `.env`, and all-or-nothing VPN access as red flags, and explain the cost of each without moralizing.

**Cannot yet:** Replace them — knows the pattern is wrong but reaches for "be more careful" rather than a structural fix.

**Observable:** Reviewing a setup, points at a shared `deploy` account and says plainly "that's a red flag, nothing here is attributable" — and can say why it got that way.

---

## Level 3 — Insists on attribution

**Can, unaided:** Set up per-person named accounts, enforce MFA, disable root/password login, and route access through a single identity source. Explains why a strong shared credential is still broken.

**Cannot yet:** Design the path itself — still assumes the answer is "named accounts with SSH keys," which is Level 3's ceiling.

**Observable:** Refuses to create or use a shared login even when it would be faster, and offboards by disabling an identity rather than hunting for keys.

---

## Level 4 — Builds the access layer

**Can, unaided:** Remove direct internet exposure from a production host and put a gated path in front of it (tunnel, mesh VPN with ACLs, managed session service, or a proxy). Explain the difference between a bastion that gives a hop and a proxy that gives an identity, and name real tools accurately.

**Cannot yet:** Handle credential lifecycle inside that layer — the path is gated but the keys behind it are still static and permanent.

**Observable:** A port scan of their production host from the open internet returns nothing interesting, and they can demonstrate that without preparation.

---

## Level 5 — Makes credentials expire

**Can, unaided:** Replace static keys with short-lived, centrally-issued credentials where the platform supports it; set and defend TTLs; eliminate or document-and-rotate every remaining long-lived secret. Answer "who still has access?" with "nobody standing."

**Cannot yet:** Design the elevation workflow around those credentials — can issue short-lived access but grants it too broadly and permanently-eligibly.

**Observable:** Cannot personally connect to production right now without first going through an issuance step, and treats that as normal rather than as friction.

---

## Level 6 — Runs elevation and emergency paths deliberately

**Can, unaided:** Separate eligible from active privilege; require a reason and a bounded window for elevation; build a break-glass path that is deliberately uncomfortable, independently credentialed, alerting, and reviewed after use.

**Cannot yet:** Reason about what happens when the credential does leak — treats identity as the only layer.

**Observable:** Elevated access they granted during last month's incident is already gone, because it expired on its own rather than because someone remembered.

---

## Level 7 — Layers the network behind the identity

**Can, unaided:** Design segmentation so the database is not routable from the internet, reason about egress as well as ingress, and articulate defence in depth as "one stolen credential is not fatal." Answers incident questions about network position without guessing.

**Cannot yet:** Prove what happened — has good preventive layers but thin evidence.

**Observable:** During an incident, can state within minutes whether the affected host could reach the database and what it could call out to, from knowledge rather than investigation.

---

## Level 8 — Can prove who did what

**Can, unaided:** Stand up attributable, off-box, retained audit trails with session or command-level detail; run periodic access reviews that actually remove things; produce evidence for an auditor or an enterprise security questionnaire without a scramble.

**Cannot yet:** Reduce the need for access in the first place — records human prod work well, but there is still a lot of it.

**Observable:** Answers "who touched production at 03:00 and what did they run?" with a name and a replay, not a theory.

---

## Level 9 — Designs the work so prod access is rarely needed

**Can, unaided:** Convert recurring privileged operations into pipeline jobs, runbooks, scripted operations, and internal support tooling. Provide safe read paths (replica, read-only role, short statement timeout) so investigation does not require the primary. Measurably shrink the set of humans who need production.

**Cannot yet:** Sequence the whole organizational migration, or make the tradeoff calls about where to stop.

**Observable:** When a teammate asks for prod access, the reflex is "what are you trying to do?" followed by building the tool — and the access request quietly goes away.

---

## Level 10 — Designs a regime others follow willingly

**Can, unaided:** Choose an access model proportional to the org's size, stack, and regulatory exposure, and defend the choice in writing against both over- and under-engineering. Sequence a migration from "everyone has the password" to a real access layer without halting delivery. Wrap legacy systems that cannot support modern auth instead of pretending they can. Recognize where "zero trust" language is covering incremental hardening, and be honest about it.

**Cannot yet:** Nothing within this guide's scope — remaining growth is domain-specific (regulatory regimes, scale, specific platform depth).

**Observable:** Engineers use the sanctioned path because it is the fastest one available, and no undocumented shared jump box has appeared behind their back — which is the only real test of an access regime.
