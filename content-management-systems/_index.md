# Content Management Systems

> How content management systems are built, chosen and lived with.

## The ladder

1. [Content, Code, and the Tree](./lessons/L01-content-code-and-the-tree.md) — What a CMS is for, who it serves, and the page tree as filing cabinet, URL structure and permission boundary all at once.
2. [Content Types as Code](./lessons/L02-content-types-as-code.md) — The coupled .NET CMS model: a content type is a C# class whose properties are simultaneously the storage schema, the template contract, and the editor UI.
3. [Blocks, Composition, and the Editing Surface](./lessons/L03-blocks-composition-and-the-editing-surface.md) — Moving from fixed page forms to editor-assembled components: blocks, content areas, the shared-versus-local decision, and the editing surface as a deliverable.
4. [The Content Lifecycle](./lessons/L04-the-content-lifecycle.md) — Content as a state machine: drafts, versions, approval workflow, scheduling, expiry — and preview as a security boundary rather than a feature.
5. [Content Modelling as Data Modelling](./lessons/L05-content-modelling-as-data-modelling.md) — Modelling things rather than layouts: escaping the page-shaped model, reference versus embed, and field ergonomics as correctness.
6. [Headless and the Delivery Contract](./lessons/L06-headless-and-the-delivery-contract.md) — What decoupling actually buys and what it hands back, with the defining idea of Contentful, Strapi, Sanity, Payload, Umbraco and Optimizely Graph.
7. [Localisation, Media, and the Assets Nobody Budgets For](./lessons/L07-localisation-media-and-assets.md) — The two subsystems that eat project timelines: language variants, tree strategy and fallback semantics; and assets as metadata plus derivatives plus rights.
8. [Delivery, Caching, and Invalidation](./lessons/L08-delivery-caching-and-invalidation.md) — Fast without stale: the invalidation chain a publish must traverse, cache keys that match real variance, and where personalisation breaks the cache deal.
9. [Extending the Platform Without Fighting It](./lessons/L09-extending-without-fighting-the-platform.md) — Supported seams versus off-seam debt, and the upgrade treadmill made concrete through the Optimizely CMS 13 breaking-change set.
10. [Choosing, and Living With the Choice](./lessons/L10-choosing-and-living-with-the-choice.md) — The platform decision defended over years: coupled versus headless honestly, MACH as contested position, migration as a content problem, and true cost of ownership.

## Reference

- [Rubric](./rubric.md) — rate yourself 1-10
- [Concepts](./concepts.md) — the route up
- [Dictionary](./dictionary.md) — every term
- [Tools](./tools.md) — the instrument panel
- [Debug](./debug.md) — the debugging playbook
- [High-level lesson](./high-level-lesson.md) — the whole guide as one standalone file
