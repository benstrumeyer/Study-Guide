# Secure SDLC — Shifting Security Left: Concepts Ladder

A route up from "why continuous beats a final audit" to "designing the whole program." Each rung assumes the ones below it.

1. **Shift-left economics.** The cost of fixing a vulnerability rises by an order of magnitude at each later phase — design, code, test, deploy, prod-incident. Security-as-continuous-discipline exists because that cost curve is real, not because "shift left" is a slogan.

2. **Security requirements as design-doc/ADR content.** Every design doc should answer a short set of security questions and carry a trigger check for when a full threat model is warranted — the goal is knowing *when* to escalate, not mastering STRIDE itself.

3. **Secure defaults & least-privilege-by-default coding habits.** Code should fail closed and start from the most restrictive permission by default, so security doesn't depend on every engineer remembering a checklist — this is defense in depth expressed as a code-level design tenet.

4. **Static analysis & secret scanning as a pre-merge habit.** SAST and secret scanners belong in the merge path, not a periodic sweep — and the real skill is triaging their output into true signal versus noise, not just running the tool.

5. **Dependency/supply-chain hygiene enforced at PR time.** A dependency bump is a code change and deserves the same review-time scrutiny as one, checked on every PR instead of surfaced only in a quarterly audit.

6. **Security testing as a first-class test category.** Abuse-case-derived tests — authz bypass, injection, boundary/fuzz input — sit in the test pyramid alongside functional tests, with DAST/fuzzing and periodic pen testing filling in what unit-level tests can't reach.

7. **CI/CD security gates & policy-as-code.** Scattered tools consolidate into a pipeline stage with explicit block-vs-warn thresholds and a named, accountable process for overriding a blocked gate.

8. **Secure deployment defaults & infrastructure hardening.** The same posture — least privilege, fail secure — extends past the code boundary into IAM roles, hardened base images, and secrets injected at runtime rather than baked into artifacts.

9. **Runtime security monitoring & detection signals.** Production needs security-relevant logging, alerting, and SLOs of its own, because some classes of attack are only visible once the system is live and under real traffic.

10. **The feedback loop.** Incidents and near-misses are the mechanism that rewrites upstream threat models, gates, and defaults — a postmortem that doesn't change an upstream artifact only fixed one instance of the problem.

11. **Security champions & distributed ownership.** The practice has to survive without one gatekeeper reviewing every PR — ownership spreads to champions embedded in teams, backed by the defaults and gates built in the earlier rungs.

12. **Secure-SDLC maturity & program design at organizational scale.** Zooming all the way out: honestly scoring maturity phase by phase, picking the next investment with a cost-curve justification, and knowing how to tell a real control from security theater.
