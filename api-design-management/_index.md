# API Design & Management

## The ladder

1. [API lifecycle overview](./lessons/L01-api-lifecycle-overview.md) — The six lifecycle stages as a loop, and the control plane / data plane split that underlies all of them.
2. [Gateway architecture](./lessons/L02-gateway-architecture.md) — The gateway as one reverse-proxy door running an ordered nine-stage pipeline, plus north-south vs east-west topology and per-stage fail-open/fail-closed policy.
3. [AuthN & AuthZ at the edge](./lessons/L03-authn-authz-at-the-edge.md) — Identity vs permission, 401 vs 403, the credential ladder, the four JWT checks, local verify vs introspection, and capability tokens against the confused-deputy problem.
4. [Rate limiting & quotas](./lessons/L04-rate-limiting-quotas.md) — Short-term protection vs long-term business governance, the four counting algorithms, the distributed shared-counter trap, and the 429 response contract.
5. [Versioning & deprecation](./lessons/L05-versioning-deprecation.md) — The version state machine, three boundary styles, the translation layer to one canonical model, the breaking/non-breaking table as a CI gate, and machine-actionable sunset headers.
6. [Observability & analytics](./lessons/L06-observability-analytics.md) — Metrics, logs and traces as three distinct questions used in sequence; RED with p99, correlation IDs, business analytics vs operational monitoring, and SLO error budgets.
7. [Developer portal & catalog](./lessons/L07-developer-portal-catalog.md) — The spec as single source of truth so every artifact regenerates and nothing drifts; design-first vs code-first, consumer-facing portal vs governance-facing catalog, and the onboarding funnel.
8. [Traffic management & resilience](./lessons/L08-traffic-management-resilience.md) — Progressive delivery (canary, blue-green, feature flags) plus the resilience quartet, load shedding, and why retries require idempotency.

## Reference

- [Rubric](./rubric.md) — rate yourself
- [Concepts](./concepts.md) — the route up
- [Dictionary](./dictionary.md) — every term
</content>
</invoke>
