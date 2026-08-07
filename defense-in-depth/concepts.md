# Defense in Depth — Concepts (the route up)

1. **no-single-point-of-trust** — Start here: assume every layer in your system can fail or be bypassed, so no single control is ever allowed to be the only thing standing between an attacker and a breach.
2. **trust-boundary** — Learn to name the exact point where a request crosses from one trust zone to another (browser to server, internet to internal network, service to service) — that's where checks must be re-enforced, not assumed.
3. **client-side-controls-are-ux-not-security** — Recognize that anything enforced only in the browser or app is convenience for the user, not a security guarantee — an attacker with a raw HTTP client bypasses it trivially.
4. **perimeter-controls-edge-and-transport** — Stand up the outermost layer (TLS, WAF, CDN, rate limiting) as the first gate a request has to pass, while understanding it's a gate, not the only one.
5. **boundary-enforcement-at-every-hop** — Repeat authentication, authorization, and schema validation at every service boundary, including calls between your own internal services — "internal" doesn't mean "trusted."
6. **structural-vs-compensating-controls** — Distinguish controls that make a failure impossible by construction (structural) from controls that only limit damage after the fact (compensating) — real depth needs both, not five copies of one.
7. **in-depth-app-logic-checks** — Push authorization and business-rule enforcement down into the application logic itself, at the point of data access, so it survives even if the route or gateway check is ever misconfigured or skipped.
8. **data-at-rest-as-last-line** — Treat encryption and least-privilege data access as the final backstop: if every layer above fails, this is what decides whether the attacker gets plaintext or garbage.
9. **blast-radius-and-network-segmentation** — Design network topology and IAM scoping so that compromising one credential, service, or container hands the attacker a small room, not the whole building.
10. **supply-chain-and-pipeline-integrity** — Treat CI/CD, dependencies, and build artifacts as attack surface in their own right — scanning, pinning, and signing them the way you'd secure any other trust boundary.
11. **assume-breach-and-observability** — Wire logging, alerting, and correlation across layers so that when a control fails silently, monitoring surfaces it before the next incident does.
12. **risk-based-layer-budgeting** — Finish at the top: consciously decide, per asset and its blast radius, how many genuinely different controls it deserves — the architect's judgment call that ties every rung below together.
