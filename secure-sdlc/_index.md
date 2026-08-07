---
title: Secure SDLC — Shifting Security Left
type: index
tags: [security, sdlc, study-guide]
---

# Secure SDLC — Shifting Security Left

Security woven through the whole lifecycle — design, code, test, deploy, run — instead of bolted on as a pre-launch audit. This guide builds the habits and artifacts that make security continuous: threat-model triggers in design docs, secure defaults in code, SAST/secret scanning at merge time, dependency hygiene on every PR, CI/CD gates with real block/warn thresholds, hardened deploys, and a feedback loop where incidents rewrite the upstream model rather than just get patched once.

## Map

- [Rubric](./rubric.md)
- [Concepts](./concepts.md)
- [Dictionary](./dictionary.md)

## Lessons

1. [The Cost Curve — Why "We'll Pen-Test Before We Ship" Fails](./lessons/L01-cost-of-fix-curve.md)
2. [Security Requirements Live in the Design Doc](./lessons/L02-security-in-the-design-doc.md)
3. [Secure by Default — Making the Safe Choice the Only Choice](./lessons/L03-secure-by-default.md)
4. [Catching It Before It's Committed — SAST, Secrets, and the Security PR Checklist](./lessons/L04-sast-secrets-pr-checklist.md)
5. [Your Dependencies Are Part of Your Codebase](./lessons/L05-dependency-supply-chain-hygiene.md)
6. [Testing for What Breaks on Purpose](./lessons/L06-testing-for-abuse-cases.md)
7. [The Pipeline Won't Ship What It Can't Verify — Security Gates in CI/CD](./lessons/L07-cicd-security-gates.md)
8. [Secure by Default, Part Two — Deploy and Runtime](./lessons/L08-secure-deploy-and-runtime.md)
9. [Closing the Loop — Incidents Rewrite the Model](./lessons/L09-closing-the-feedback-loop.md)
10. [Designing a Secure SDLC for an Organization](./lessons/L10-secure-sdlc-program-design.md)
