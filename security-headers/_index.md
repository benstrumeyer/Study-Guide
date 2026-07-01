# Security Headers & Transport Hardening — Cheap Fixes, Expensive Ignorance

> > The cheapest security leverage you will ever touch — a handful of response-header lines that neutralize whole classes of attack, and the one-character misconfig that exfiltrates your users' data.

## Map
- [Rubric (rate yourself 1-10)](./rubric.md)
- [Concepts ladder (the route up)](./concepts.md)
- [Dictionary (every term)](./dictionary.md)

## Lessons
- [L01: reading the response: what your server is actually telling the browser](./lessons/L01-reading-the-response.md)
- [L02: the same-origin backdrop: the wall every header tightens or opens](./lessons/L02-same-origin-backdrop.md)
- [L03: hsts and the https floor: committing the browser to encryption](./lessons/L03-hsts-https-floor.md)
- [L04: clickjacking and framing control: who may put your page in a frame](./lessons/L04-clickjacking-framing.md)
- [L05: cors without opening a hole: the one line that exfiltrates your data](./lessons/L05-cors-without-a-hole.md)
- [L06: samesite cookies and csrf: cutting the cookie off at the cross-site border](./lessons/L06-samesite-cookies-csrf.md)
- [L07: engineering a real csp: from useless boilerplate to a policy that stops xss](./lessons/L07-engineering-a-real-csp.md)
- [L08: the supporting cast and subresource integrity: the headers behind the headlines](./lessons/L08-supporting-cast-sri.md)
- [L09: transport and the full header posture: a lock is only as good as its door](./lessons/L09-transport-full-posture.md)
- [L10: designing the header posture as a platform default: make secure the path of least resistance](./lessons/L10-posture-as-platform-default.md)