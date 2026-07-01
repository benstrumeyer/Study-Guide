# Data Modeling & Consistency — The Schema Is the Contract That Outlives Everything

> > Code is rewritten constantly; the data model is the layer everything else must agree with — learn where rigor pays and where it is wasted.

## Map
- [Rubric (rate yourself 1-10)](./rubric.md)
- [Concepts ladder (the route up)](./concepts.md)
- [Dictionary (every term)](./dictionary.md)

## Lessons
- [L01: entities, attributes, relationships: your first honest model](./lessons/L01-er-sketch.md)
- [L02: normalization and the shape of truth](./lessons/L02-normal-forms.md)
- [L03: model for the access pattern, not the domain](./lessons/L03-model-for-access.md)
- [L04: denormalization as a deliberate trade](./lessons/L04-denormalize-on-purpose.md)
- [L05: relational vs document, and finding the aggregate boundary](./lessons/L05-relational-vs-document.md)
- [L06: modeling change: soft deletes, audit logs, and temporal data](./lessons/L06-history-and-time.md)
- [L07: polymorphism, inheritance, and hierarchies](./lessons/L07-polymorphism-and-trees.md)
- [L08: transactions, isolation levels, and the anomalies](./lessons/L08-isolation-and-anomalies.md)
- [L09: zero-downtime migration of a live model](./lessons/L09-expand-contract-migration.md)
- [L10: consistency across services, and the schema as lasting contract](./lessons/L10-sagas-outbox-contract.md)