---
title: "Load & Performance Testing: Concepts Ladder"
tags: [load-performance-testing, load-testing, k6, gatling, locust, capacity-planning, study-guide, concepts]
---

# Load & Performance Testing: Concepts Ladder

The route up, rung by rung — each one a short statement of the idea, expanded fully in its matching lesson.

1. **A load test is a falsifiable question, not a vibe check** — you state the claim before you run the tool, so the run either confirms or refutes something specific instead of just producing a number to feel good about.
2. **The taxonomy: load vs stress vs soak vs spike** — each test type answers a different, specific question about the system (meets SLOs at expected traffic, where it breaks, does it degrade over hours, does it survive a surge).
3. **Percentiles and tail latency** — averages lie; SLIs and pass/fail gates live in p95/p99/p99.9, not the mean, because the slowest requests are the ones users and downstream systems actually feel.
4. **Tool anatomy** — k6, Gatling, and Locust have different scripting models, protocol support, and team fit, and picking the right one is itself a competence.
5. **Traffic shape realism** — request mix, arrival pattern, think time, and payload distribution separate a trustworthy number from a fantasy one built on a flat hammer.
6. **Coordinated omission** — closed-loop generators silently omit exactly the latency measurements that matter during a stall, making a struggling system look fine.
7. **Finding the knee** — ramped load reveals saturation and the one bottleneck resource that gives out first; that bend, not the eventual crash, is real capacity.
8. **Soak and spike dynamics** — leaks and drift only show up over hours of sustained load; shock and recovery only show up in the seconds around a sudden surge.
9. **Backpressure and graceful degradation** — proving under test that the system sheds load and bends instead of collapsing once it's past the knee.
10. **Safe execution** — blast-radius control, staging parity, and production game days keep a stress test on purpose, not an accident.
11. **Continuous performance testing** — CI gates, performance budgets, and regression trend tracking turn a one-time test into an ongoing discipline.
12. **Capacity forecasting and the org-wide performance testing program** — standardized tooling, ownership, and cadence that keeps every team ahead of its own growth curve.
