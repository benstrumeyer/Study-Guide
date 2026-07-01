# OWASP Top 10 in Practice — Shipping the Fix

> > The vulnerabilities that still cause most breaches — and the remediation patterns that ship in a pull request. Learn to read your own code like an attacker.

## Map
- [Rubric (rate yourself 1-10)](./rubric.md)
- [Concepts ladder (the route up)](./concepts.md)
- [Dictionary (every term)](./dictionary.md)

## Lessons
- [L01: naming the flaws: the vocabulary of what goes wrong](./lessons/L01-naming-the-flaws.md)
- [L02: the attacker's mindset: trust boundaries and never trusting the client](./lessons/L02-attacker-mindset.md)
- [L03: injection — sql and friends: when data becomes code](./lessons/L03-injection-sql-and-friends.md)
- [L04: xss — the three faces and csp: output encoding by context](./lessons/L04-xss-three-faces-and-csp.md)
- [L05: broken access control and idor: default-deny, object-level, server-side](./lessons/L05-broken-access-control-idor.md)
- [L06: ssrf — server-side request forgery: allow-list the resolved ip](./lessons/L06-ssrf-server-side-request-forgery.md)
- [L07: deserialization, misconfiguration, and cryptographic failures: defaults and primitives](./lessons/L07-deserialization-misconfig-crypto.md)
- [L08: reading a diff like an attacker: source-to-sink review](./lessons/L08-reading-a-diff-like-an-attacker.md)
- [L09: remediation patterns and defense in depth: structural vs compensating](./lessons/L09-remediation-patterns-defense-in-depth.md)
- [L10: designing vulnerability classes out of existence: secure by default](./lessons/L10-designing-classes-out-of-existence.md)