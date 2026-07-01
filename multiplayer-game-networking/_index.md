# Multiplayer & Game Networking — Sync, Lag, and Authority

> From single-player to networked games: client-server, prediction, reconciliation, and cheat-resistance.

## Map
- [Rubric (rate yourself 1-10)](./rubric.md)
- [Concepts ladder (the route up)](./concepts.md)
- [Dictionary (every term)](./dictionary.md)

## Lessons
- [L01: Why Networked Games Are Hard](./lessons/L01-the-latency-problem.md)
- [L02: How Bits Cross the Wire: UDP, TCP, and Reliability](./lessons/L02-packets-and-transport.md)
- [L03: Topologies: Client-Server, Peer-to-Peer, and the Host](./lessons/L03-who-hosts-the-game.md)
- [L04: Never Trust the Client: Authority and Game State](./lessons/L04-the-authoritative-server.md)
- [L05: Input, State, and Snapshot Synchronization](./lessons/L05-what-to-synchronize.md)
- [L06: Client-Side Prediction and Server Reconciliation](./lessons/L06-predicting-the-local-player.md)
- [L07: Entity Interpolation and Extrapolation](./lessons/L07-smoothing-the-other-players.md)
- [L08: Lag Compensation, Bandwidth Budgets, and Interest Management](./lessons/L08-fairness-and-budgets.md)
- [L09: Deterministic Lockstep and Rollback Netcode](./lessons/L09-lockstep-versus-rollback.md)
- [L10: Matchmaking, Anti-Cheat, and Choosing the Right Model](./lessons/L10-architecting-the-whole-system.md)