# Linear — Product & Issue Management for Software Teams

> From "I file tickets in Linear" to "I design a coherent, agent-driven product-operations system on top of Linear's model and drive it through the API and MCP."

## Map
- [Rubric (rate yourself 1-10)](./rubric.md)
- [Concepts ladder (the route up)](./concepts.md)
- [Dictionary (every term)](./dictionary.md)
- [High-level lesson (the full ladder, self-contained, read-aloud)](./high-level-lesson.md)

## Lessons
- [L01: what linear is and the shape of the tool](./lessons/L01-what-linear-is-and-the-shape-of-the-tool.md)
- [L02: issues and workflow states](./lessons/L02-issues-and-workflow-states.md)
- [L03: teams, workflows, and triage](./lessons/L03-teams-workflows-and-triage.md)
- [L04: cycles — the execution rhythm](./lessons/L04-cycles-the-execution-rhythm.md)
- [L05: projects and milestones](./lessons/L05-projects-and-milestones.md)
- [L06: views, filters, labels, and relations](./lessons/L06-views-filters-labels-and-relations.md)
- [L07: initiatives, roadmaps, and continuous planning](./lessons/L07-initiatives-roadmaps-and-continuous-planning.md)
- [L08: integrations, intake, and automation](./lessons/L08-integrations-intake-and-automation.md)
- [L09: the graphql api, sdk, and webhooks](./lessons/L09-graphql-api-sdk-and-webhooks.md)
- [L10: agents, mcp, and agent-driven product operations](./lessons/L10-agents-mcp-and-agent-driven-product-operations.md)

## What this covers
Linear is an opinionated, keyboard-first, local-first issue tracker and product-planning tool built around a single coherent data model: issues roll up into cycles, projects, and initiatives, and every one of those objects is queryable and mutable through a public GraphQL API, a TypeScript SDK, webhooks, and an official MCP server. This guide climbs from the atomic unit (an issue moving through a workflow) all the way to designing an agent-driven product-operations system — which is the rung that matters most when you're driving Linear through MCP rather than clicking around the UI.

## The three layers
1. **The atomic layer** — issues and the workflow states they move through. Everything else groups or programs these.
2. **The organizing layer** — teams, triage, cycles, projects, milestones, initiatives, views. How work is structured, planned, and made visible.
3. **The programmable layer** — the GraphQL API, SDK, webhooks, the MCP server, and Linear Agent. How humans *and* agents take actions on the model.
