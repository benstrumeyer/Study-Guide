# Cloud-Native Architecture

> What cloud-native actually means (not just "runs in the cloud").

A 10-rung ladder from beginner to mastery.

- [Rate yourself](./rubric.md)
- [The route up (concepts)](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-level lesson (mobile mini-course)](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|--------------|
| 1 | [What Cloud-Native Actually Means](./lessons/L01-what-cloud-native-means.md) | Cloud-native is a set of design commitments (disposable, automated, elastic, managed-service-backed), not a hosting location — the opposite of lift-and-shift. |
| 2 | [The Twelve-Factor App](./lessons/L02-twelve-factor-app.md) | The canonical checklist whose every factor pushes a service toward being portable, stateless, and disposable. |
| 3 | [Statelessness and Cattle, Not Pets](./lessons/L03-statelessness-cattle-not-pets.md) | Instances must be interchangeable and disposable, which means keeping no local state and pushing all state into backing services. |
| 4 | [Externalized Config and Secrets](./lessons/L04-externalized-config-and-secrets.md) | Config lives in the environment so one immutable build runs everywhere, and secrets get a dedicated store rather than plaintext env vars. |
| 5 | [Containers and Orchestration](./lessons/L05-containers-and-orchestration.md) | The container is the immutable unit of packaging; the orchestrator runs many of them across machines from declared desired state — cross-links the docker and kubernetes guides. |
| 6 | [Health, Readiness, and Graceful Shutdown](./lessons/L06-health-and-readiness-probes.md) | Liveness, readiness, and startup probes plus SIGTERM-based draining are the contract that makes self-healing and disposability lossless. |
| 7 | [Horizontal Scaling and Autoscaling](./lessons/L07-horizontal-scaling-and-autoscaling.md) | Scale out with interchangeable replicas and let an autoscaler track a demand signal — while naming cold-start lag, thrash, and the stateful bottleneck. |
| 8 | [Immutable Infrastructure and Managed-Services-First](./lessons/L08-immutable-infra-and-managed-services.md) | Replace instances wholesale instead of patching them, and buy the undifferentiated heavy lifting rather than self-hosting commodity plumbing. |
| 9 | [Observability Built In](./lessons/L09-observability-built-in.md) | Ephemeral distributed systems can't be debugged by SSH, so logs, metrics, and traces correlated by trace ID must be designed in from the start. |
| 10 | [The CNCF Landscape and When Cloud-Native Is Overkill](./lessons/L10-cncf-landscape-and-when-not-to.md) | Read the CNCF ecosystem qualitatively as a shopping map, and exercise the architect's discipline of recommending against the full stack for small systems. |
