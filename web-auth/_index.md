# Web Auth & Identity — OAuth2/OIDC, Sessions & JWT

> > Authentication done right: sessions, tokens, OAuth2/OIDC, and the threat model — climbing from a working login form to architecting identity, where the easy path is the secure path and you never roll your own crypto.

## Map
- [Rubric (rate yourself 1-10)](./rubric.md)
- [Concepts ladder (the route up)](./concepts.md)
- [Dictionary (every term)](./dictionary.md)

## Lessons
- [L01: the two questions: authentication vs authorization](./lessons/L01-authn-vs-authz.md)
- [L02: sessions and cookies: keeping someone logged in](./lessons/L02-sessions-and-cookies.md)
- [L03: the threat model: xss, csrf, and where credentials live](./lessons/L03-threat-model-xss-csrf.md)
- [L04: jwt: what a signed token actually is](./lessons/L04-jwt-anatomy-and-verification.md)
- [L05: sessions vs jwt: choosing a server-side auth strategy](./lessons/L05-sessions-vs-jwt-strategy.md)
- [L06: oauth2 roles, grants, and why "login with google" exists](./lessons/L06-oauth2-roles-and-grants.md)
- [L07: pkce, oidc, and doing the authorization-code flow right](./lessons/L07-pkce-and-oidc.md)
- [L08: token lifecycle: refresh, rotation, revocation, and logout](./lessons/L08-token-lifecycle-and-logout.md)
- [L09: sso, federation, and the bff pattern](./lessons/L09-sso-federation-bff.md)
- [L10: identity architecture: build-vs-buy, standards judgment, and defense in depth](./lessons/L10-identity-architecture-build-vs-buy.md)