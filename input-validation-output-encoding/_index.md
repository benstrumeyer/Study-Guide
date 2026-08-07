---
title: "Input Validation & Output Encoding"
type: index
tags: [security, input-validation, output-encoding, injection, sanitization, appsec]
---

# Input Validation & Output Encoding

Every injection vulnerability — SQLi, XSS, command injection, template injection, path traversal — is the same failure wearing a different interpreter's clothes: untrusted data crossed a trust boundary without the treatment its destination required. This guide builds the discipline of validating on input (allowlists, canonicalization) and encoding on output (context-aware encoders, parameterization) so the fix generalizes across the entire long tail of interpreters, not just the ones with famous acronyms.

## Map

- [Rubric](./rubric.md) — rate yourself 1-10 across the discipline's core skills
- [Concepts Ladder](./concepts.md) — the route from one string, many destinations to an org-wide platform standard
- [Dictionary](./dictionary.md) — every term in this guide, defined

## Lessons

1. [One String, Many Destinations](./lessons/L01-one-string-many-destinations.md)
2. [Allowlists: Designing What's Permitted, Not What's Forbidden](./lessons/L02-designing-allowlists.md)
3. [Canonicalize Before You Validate](./lessons/L03-canonicalize-before-validate.md)
4. [Parameterization Beyond SQL](./lessons/L04-parameterization-beyond-sql.md)
5. [Building a Context-Aware Encoder](./lessons/L05-context-aware-encoder.md)
6. [The Shell and the Filesystem: Argv Arrays and Path Containment](./lessons/L06-shell-and-filesystem-hardening.md)
7. [The Long Tail of Interpreters: Templates, Logs, and Structured Queries](./lessons/L07-long-tail-of-interpreters.md)
8. [Layering Compensating Controls Without Papering Over the Core](./lessons/L08-compensating-controls-without-theater.md)
9. [Proving the Boundary Holds: Fuzzing and Exploit-Then-Fix Tests](./lessons/L09-fuzzing-and-exploit-then-fix.md)
10. [The Architect: Making the Safe Path the Only Path](./lessons/L10-safe-path-by-default.md)
