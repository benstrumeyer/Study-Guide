# Design: Defense in Depth — Securing Every Layer

**Cluster:** security
**Scope:** Securing client → edge → transport → API → app logic → data-at-rest → infra → CI/CD → dependencies; the "no single point of trust" principle; layered controls so one failed control is not a breach.

## Ladder (concepts_ladder)

1. no-single-point-of-trust — every layer must assume every other layer can fail or be bypassed
2. trust-boundary — the exact point where a request crosses from one zone of trust to another and must be re-checked
3. client-side-controls-are-ux-not-security — anything enforced in the browser/app is convenience, never a guarantee
4. perimeter-controls-edge-and-transport — TLS, WAF, CDN, rate limiting as the first gate, not the only gate
5. boundary-enforcement-at-every-hop — authn/authz/schema checks repeated at each service boundary, including internal calls
6. structural-vs-compensating-controls — controls that make a failure impossible by construction vs controls that limit damage after the fact
7. in-depth-app-logic-checks — authorization and business-rule enforcement inside the code path itself, not just at the route
8. data-at-rest-as-last-line — encryption and least-privilege data access as the final backstop if every layer above fails
9. blast-radius-and-network-segmentation — containing what a single compromised credential, service, or container can reach
10. supply-chain-and-pipeline-integrity — treating CI/CD, dependencies, and build artifacts as attack surface, not a trusted black box
11. assume-breach-and-observability — logging, alerting, and correlation so a layer's silent failure becomes a visible signal
12. risk-based-layer-budgeting — consciously deciding how many genuinely different controls an asset gets, sized to its blast radius

## Lessons

| # | Filename | Title | Teaches | Artifact |
|---|---|---|---|---|
| 1 | `L01-one-control-one-breach.md` | One Control, One Breach: Why Defense in Depth Exists | no-single-point-of-trust; trust-boundary; structural-vs-compensating-controls (introduced) | A one-page breach post-mortem diagram (real or hypothetical incident) showing the one control in place, exactly how it failed, and which layer should have caught the attacker next but didn't exist. |
| 2 | `L02-never-trust-the-client.md` | Never Trust the Client | client-side-controls-are-ux-not-security; trust-boundary | An exploit script (curl/HTTP client) that bypasses a form's client-side validation and hits the raw API directly, with a one-line note on the server-side check that should have caught it. |
| 3 | `L03-the-perimeter-tls-edge.md` | The Perimeter: TLS, Edge, and the First Gate | perimeter-controls-edge-and-transport; no-single-point-of-trust | A perimeter config (TLS termination + one WAF or rate-limit rule + one CDN/edge rule) plus a written note on what a malicious request that gets past this layer still has to face next. |
| 4 | `L04-the-api-boundary.md` | The API Boundary: Re-Checking Everything at Every Hop | boundary-enforcement-at-every-hop; trust-boundary | An API gateway/middleware config that authenticates, authorizes, and schema-validates a request at the service boundary, plus a test proving a request that bypasses the edge and calls the API directly is still rejected. |
| 5 | `L05-app-logic-doesnt-trust-frontdoor.md` | Application Logic Doesn't Trust Its Own Frontdoor | in-depth-app-logic-checks; structural-vs-compensating-controls | A code change adding an in-function authorization/ownership check at the point of data access, plus a test that disables the route-level check and confirms the app-logic check alone still blocks the unauthorized action. |
| 6 | `L06-data-at-rest-last-line.md` | Data at Rest: The Last Line | data-at-rest-as-last-line; risk-based-layer-budgeting (introduced) | A data-at-rest control (field/column-level encryption or a least-privilege DB role scoped to one table) plus a written statement of exactly what an attacker who reaches the raw disk/DB actually gets. |
| 7 | `L07-infra-network-blast-radius.md` | Infra and the Network: Containing the Blast Radius | blast-radius-and-network-segmentation; risk-based-layer-budgeting | A network segmentation + least-privilege IAM config for one service (subnet/security-group boundary plus a scoped IAM role) with a written blast-radius statement: if this one credential leaks, an attacker can reach X and nothing else. |
| 8 | `L08-pipeline-supply-chain-attack-surface.md` | The Pipeline and the Supply Chain Are Attack Surface Too | supply-chain-and-pipeline-integrity | A CI/CD pipeline config with dependency scanning, lockfile-pinning enforcement, and artifact signing/provenance wired in, plus a note on which supply-chain attack class each control defeats (typosquat, compromised maintainer, build-server compromise). |
| 9 | `L09-assume-breach-observability.md` | Assume Breach: Making Every Layer's Failure Visible | assume-breach-and-observability; no-single-point-of-trust (deepened into detection) | A cross-layer alert correlating signals from at least two layers (e.g., a WAF block plus an auth failure plus an anomalous DB query) with a written incident-response trigger describing what a human does when it fires. |
| 10 | `L10-architect-budgeting-layers-by-risk.md` | The Architect: Budgeting Layers by Risk Across the Org | risk-based-layer-budgeting; structural-vs-compensating-controls; no-single-point-of-trust (org-wide) | An org-level defense-in-depth architecture doc: a layer-by-layer control matrix across the full client-to-dependencies path for one real system, with a risk-based justification for how many layers each asset class gets and a review cadence. |

## Rubric dimensions

1. Can you name your system's trust boundaries end to end — client, edge, transport, API, app logic, data, infra, pipeline?
2. Do you distinguish structural fixes from compensating controls, or do you stack redundant controls of the same type and call it depth?
3. Would your app logic still enforce authorization if the route-level or gateway-level check were disabled?
4. Is data at rest encrypted and access-scoped such that a full breach of every layer above still doesn't yield plaintext?
5. Can you state the blast radius of any single leaked credential in your infrastructure?
6. Is your CI/CD pipeline and dependency chain treated as attack surface (signing, scanning, pinning), or as a trusted black box?
7. When one layer's control fails or is bypassed, does anything alert on it, or does the failure stay silent until the next incident?
8. Can you justify, per asset or data class, how many layers of defense it has and why that number is enough?
9. Do you have a rehearsed assume-breach response, or does every incident start investigation from zero?
10. Have you personally tried to bypass your own client-side or edge controls to verify what's actually enforced downstream?
11. Can you point to one control in your system that is genuinely redundant (same failure mode as another) versus one that is orthogonal?
12. Does your architecture documentation show the layer-by-layer control matrix, or does "security" live only in one team's head?

## Existing-guide crosslinks

security-headers, cloudfront, networking, api-design, rest, authorization, web-auth, owasp-top-10, domain-driven-design, database-internals, relational-databases, postgresql, secrets-management, aws, kubernetes, docker, terraform, cicd-pipelines, github-actions, incident-response, sre-reliability-engineering, opentelemetry, slos-and-alerting, threat-modeling, systems-thinking, design-docs-adrs, risk-management, distributed-systems, system-design, microservices, privacy-compliance-law

## Missing concept guide flagged by design

- **software-supply-chain-security** — Lesson 8 needs a coherent supply-chain threat-model guide (SBOMs, artifact signing/provenance, dependency confusion/typosquatting, lockfile integrity, build-server compromise). No existing guide owns this: `cicd-pipelines` covers pipeline mechanics, `github-actions` is tool-specific, `secrets-management` covers credentials — none teaches the supply-chain threat model itself. Substantial and central enough to warrant its own laddered guide rather than folding into an existing one.
