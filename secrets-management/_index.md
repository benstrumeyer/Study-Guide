# Secrets & Key Management — Keeping Credentials Out of Code

> > From the hardcoded API key to org-wide leak response: how to manage secrets at the platform level and never in code.

## Map
- [Rubric (rate yourself 1-10)](./rubric.md)
- [Concepts ladder (the route up)](./concepts.md)
- [Dictionary (every term)](./dictionary.md)

## Lessons
- [L01: what a secret is and why code is the worst place for it](./lessons/L01-what-a-secret-is.md)
- [L02: environment variables and the .env file](./lessons/L02-env-vars-and-dotenv.md)
- [L03: why environment variables aren't enough](./lessons/L03-why-env-vars-arent-enough.md)
- [L04: the secret manager as source of truth](./lessons/L04-the-secret-manager.md)
- [L05: encryption at rest and envelope encryption](./lessons/L05-encryption-at-rest-envelope.md)
- [L06: identity-based access, not stored credentials](./lessons/L06-identity-based-access.md)
- [L07: rotation and dynamic, short-lived credentials](./lessons/L07-rotation-and-dynamic-secrets.md)
- [L08: secrets in ci/cd and containers](./lessons/L08-secrets-in-cicd-and-containers.md)
- [L09: secrets in gitops: sops, sealed secrets, and encrypted-in-repo](./lessons/L09-gitops-sops-sealed-secrets.md)
- [L10: the architect: org-wide secret hygiene and leak response](./lessons/L10-architect-org-hygiene-leak-response.md)