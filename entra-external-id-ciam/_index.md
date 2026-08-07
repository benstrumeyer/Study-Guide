# Microsoft Entra External ID & CIAM

> Customer identity (CIAM) on Microsoft Entra External ID, and its relationship to the older Azure AD B2C.

## The ladder

1. [Two Products, One Platform: Workforce vs External Identity](./lessons/L01-workforce-vs-external-tenants.md) — External ID is an umbrella over two tenant configurations chosen at creation time; plus Azure AD B2C's real, widely mis-stated status.
2. [The External Tenant and the App Registration](./lessons/L02-external-tenant-and-app-registration.md) — Getting the ciamlogin authority, the forced single-tenant account type, and the restricted permission surface right before anything else.
3. [User Flows: Sign-Up and Sign-In You Configure, Not Code](./lessons/L03-user-flows-signup-signin.md) — The configured journey model, and the disappearance of the Identity Experience Framework and XML custom policies.
4. [Wiring a Client: MSAL, Redirect Flows, and the Grant Matrix](./lessons/L04-client-wiring-msal-pkce.md) — Connecting SPA, web, and mobile clients with MSAL v5.x, and knowing exactly which OAuth2 grants an external tenant honors.
5. [Tokens and API-Side Validation](./lessons/L05-tokens-and-api-validation.md) — ID vs access vs refresh tokens, and pointing the API validator at the ciamlogin discovery document instead of hardcoding an issuer.
6. [Attributes, Claims, and What Ends Up in the Token](./lessons/L06-attributes-and-claims.md) — Directory extension attributes and their hard limits, plus the two claim-customization deltas from workforce.
7. [Identity Providers, Authentication Methods, MFA, and Conditional Access](./lessons/L07-idps-methods-mfa-conditional-access.md) — The real external-tenant methods matrix, the shortened federation list, and the strict Conditional Access subset.
8. [Extensibility: Custom Authentication Extensions and Native Auth](./lessons/L08-extensibility-and-native-auth.md) — Event-driven REST hooks with hard latency and rate budgets, and the in-app UI escape hatch that costs you browser SSO.
9. [Scale, Limits, Cost, and Operating the Tenant](./lessons/L09-scale-limits-and-operations.md) — Throughput arithmetic, object ceilings, HSC mode's capability tradeoff, seven-day logs, and all-users MAU billing.
10. [Coexistence, Migration, and the Platform Call](./lessons/L10-b2c-coexistence-and-platform-judgment.md) — Reading the Migration Policy Analyzer as a scoping instrument, designing coexistence, and marking the edges of the map honestly.

## Reference

- [Rubric](./rubric.md) — rate yourself 1-10
- [Concepts](./concepts.md) — the route up
- [Dictionary](./dictionary.md) — every term
- [Tools](./tools.md) — the instrument panel
- [Debug](./debug.md) — the debugging playbook
- [High-level lesson](./high-level-lesson.md) — the whole guide as one standalone file
