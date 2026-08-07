# Secure SDLC — Shifting Security Left: Dictionary

**Abuse case**
A scenario describing how a feature could be misused or attacked rather than how it's meant to be used — the security-testing counterpart to a use case. Abuse cases are the source material for authz-bypass, injection, and boundary/fuzz test cases.

**Break-the-build threshold**
The severity or count level at which a CI/CD security check fails the build outright rather than just warning. Setting this deliberately (not defaulting to "block everything" or "block nothing") is what separates a real gate from noise.

**Cost-of-fix curve**
The empirical pattern that a vulnerability costs roughly an order of magnitude more to fix at each later SDLC phase — cheapest in design, most expensive after a production incident. It's the economic argument underpinning shift-left.

**DAST (dynamic application security testing)**
Security testing that probes a running application from the outside, sending real requests to find vulnerabilities like injection or misconfiguration. Complements SAST, which reads source code without executing it.

**Defense in depth**
Layering multiple independent security controls so that no single failure exposes the whole system. At the code level this means not relying on one gate (e.g., only a firewall) when input validation, authz checks, and secure defaults could each independently catch the same issue.

**Exception process (gate override)**
The defined, accountable path for shipping past a failed security gate anyway — who can approve it, what gets recorded, and for how long the exception is valid. Without one, engineers route around gates informally and the gate stops meaning anything.

**Fail securely / fail closed**
The principle that when something goes wrong (an error, a timeout, a missing config), the system should default to denying access rather than granting it. The opposite — failing open — turns bugs into security holes.

**Hardened base image**
A container or VM base image that has been stripped of unnecessary packages, patched, and configured with secure defaults before any application code is added, so every service built from it inherits a smaller attack surface.

**IaC scanning (infrastructure-as-code scanning)**
Static analysis run against infrastructure definitions (Terraform, CloudFormation, Kubernetes manifests, etc.) to catch misconfigurations — like an overly permissive IAM policy or a public storage bucket — before they're ever applied.

**Least privilege**
Granting a user, service, or process only the access it needs to do its job, nothing more. It's the design tenet behind secure defaults: start from zero access and add exactly what's required.

**Policy-as-code**
Expressing security and compliance rules (what's allowed, what blocks a merge or deploy) as versioned, testable code rather than a wiki page or a person's memory, so the rules run automatically in the pipeline.

**Reachability (finding triage)**
Whether a flagged vulnerability is actually exploitable in how the code is used — e.g., a vulnerable function in a dependency that's never called by the app. Reachability analysis is the main tool for separating true signal from noise in scanner output.

**SAST (static application security testing)**
Security analysis that scans source code (without running it) for known vulnerable patterns — SQL injection, hardcoded secrets, insecure deserialization, and similar. Typically wired into pre-commit hooks or PR checks so findings surface before merge.

**SCA (software composition analysis)**
Scanning a project's dependency tree against known-vulnerability databases to flag vulnerable or outdated third-party packages. The mechanism behind dependency hygiene enforced at PR time rather than a periodic audit.

**Secret scanning**
Automated detection of credentials, API keys, and tokens accidentally committed to source code, run at commit or PR time so a leaked secret is caught (and ideally blocked) before it's merged, not after it's already exposed in history.

**Secure default**
A configuration or code behavior chosen so that the safe option is the one that happens automatically, without the engineer having to remember to opt in to it. Least privilege and fail-secure are the two most common instances of this principle.

**Secure-SDLC maturity model**
A framework for honestly scoring how far a secure-SDLC practice has progressed across each lifecycle phase (design, code, test, deploy, run), used to identify the weakest phase and justify where to invest next.

**Security champion**
An engineer embedded in a regular product team (not on a central security team) who carries extra security context and ownership for that team's code, spreading security practice without requiring a central gatekeeper to review everything.

**Security debt**
Accumulated, unaddressed security risk — missing controls, unpatched dependencies, un-threat-modeled features — treated the same way as technical debt: it doesn't block you today, but it compounds and gets more expensive to pay down the longer it sits.

**Security gate (block vs. warn)**
A checkpoint in the CI/CD pipeline where a security check either fails the build (block) or reports the issue without stopping it (warn). Deciding which category a given check belongs in is a policy decision, not just a tooling default.

**Security signal / security SLO**
A defined, monitored production metric or log pattern that indicates a security-relevant event (failed auth spikes, anomalous access patterns) with an explicit target and alert routing — the runtime equivalent of an availability SLO.

**Security theater**
A control, gate, or review that exists and looks like it's protecting something but isn't actually reducing risk — e.g., a checklist nobody reads, or a gate that's always overridden. Detecting it requires checking whether the control has ever actually caught or blocked anything real.

**Shift left**
Moving security activities (threat modeling, testing, review) earlier in the SDLC — toward design and code — instead of concentrating them at the end as a pre-release audit. The name refers to moving left on a left-to-right timeline diagram of the SDLC phases.

**Threat-model trigger**
A defined condition (e.g., new external-facing endpoint, new data classification, new trust boundary) that signals a feature needs a full threat-model review, so threat modeling happens selectively and predictably instead of either never or for everything.
