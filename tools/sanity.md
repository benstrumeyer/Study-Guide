# Sanity

> A document-store headless CMS: schemaless-ish JSON documents in a vendor-hosted Content Lake, queried with GROQ rather than SQL or REST filters. **Concept guide:** [content-management-systems](../content-management-systems/_index.md) in the study-guides workspace.

## Headless CMS Comparison

The first row is the one that decides the rest. Everything else — how you query, what a migration costs, whether you can `JOIN` — follows from whether the product stores *documents* or *rows*.

| | **Sanity** | **Contentful** | **Strapi** | **Payload** | **Directus** | **Storyblok** | **Prismic** | **TinaCMS** |
|---|---|---|---|---|---|---|---|---|
| **Storage model** (the deciding axis) | **Document store** — JSON docs with `_id`/`_type`, no fixed table shape | Document-ish — typed *entries* against a content type | **Relational** — SQL tables, one per content type | **Either** — Postgres/SQLite (Drizzle, relational) *or* MongoDB (Mongoose, document) | **Relational** — wraps a SQL schema it did not create | Document — *stories* built of nested *bloks* | Document — repository of documents | **No database** — Markdown/MDX/JSON files in git |
| **Who owns the datastore** | Vendor (Content Lake) | Vendor | **You** — you provision the DB | **You** — you bring the DB | **You** — it's your pre-existing DB | Vendor | Vendor | **You** — it's your repo |
| **Schema authority** | Studio schema, applied at write time by convention | Contentful content types | Strapi generates + owns the tables | Payload config generates the tables | **The database is the source of truth**; Directus reflects it | Block schemas in the space | Custom Types | Files + a typed schema |
| **Query interface** | **GROQ** ("Graph-Relational Object Queries") + GraphQL | REST (CDA/CMA) + GraphQL | REST + GraphQL | REST + GraphQL + **Local API** (in-process, no HTTP hop) | REST + GraphQL **auto-generated from your schema** | REST + GraphQL | REST + GraphQL + GraphQuery | GraphQL over the files |
| **Hosting** | Hosted only | Hosted only | Self-host or Strapi Cloud | **Self-host, installed into a Next.js app** | Self-host or Directus Cloud | Hosted only | Hosted | Self-host or TinaCloud |
| **Core license** | Studio npm package MIT; **backend is proprietary SaaS** | Proprietary | MIT community edition; EE proprietary | MIT | **MSCL-1.0-GPL** — source-available, bars competing use, converts to GPL-3.0 on each version's 4th anniversary | Proprietary | Proprietary | Apache-2.0 |
| **The entry-tier limit that bites** | **Free datasets are public**; only 2 datasets | 10,000 records in the one free Starter Space | — (self-hosted) | — (self-hosted) | Core: 3 seats / 25 collections | **1 space** on Free *and* $99 Growth — no dev/staging split | **1 user** on Free | 2 users on Free |
| **Known for** | GROQ + real-time collaborative Studio | Enterprise structured-content hub | Admin UI over a SQL schema it owns | Next.js-native, code-first | Instant API over a database you already have | The visual click-to-edit editor | Slices (composable page sections) | Git-based editing, content in PRs |

## Project vs Dataset vs Document

Sanity's three nesting levels get used interchangeably in conversation, and the security model turns on telling them apart.

| | Definition | Example |
|---|---|---|
| **Project** | The top-level container. Owns billing, membership, and the `projectId`. Robot tokens are issued here — *"Project robot tokens can only perform actions on an individual project."* | `projectId: "abc123"` — and it ships in your client bundle |
| **Dataset** | A named bucket of documents inside a project. This is the unit that is public or private, and the unit plans are metered in. | `production`, `staging` |
| **Document** | A JSON object with an `_id` and a `_type`. The thing GROQ actually returns. | `product-123`, `drafts.product-123` |

**Synthesis:** visibility is configured per *dataset*, but tokens are issued per *project* — so the boundary you designed is one level tighter than the boundary you were actually sold, unless you buy Enterprise custom roles.

## Gotchas & Mental Model Traps

1. **"Our dataset is private — it's our project, nobody else has the ID."** On the free plan datasets are **public**, and public means exactly what it says: *"everyone can query for content in the dataset without being authorized."* The `projectId` ships in the client bundle, so anyone who views source can query every published document — prices, unreleased titles, internal notes — with no token at all. Going private requires a paid plan.

2. **"Publishing in the CMS is what starts the drop."** It cannot be. A published document in a public dataset is world-readable the instant it is published, so "publish at 10am" leaks the drop to anyone polling the API beforehand. The published state is a *content* state, not an *embargo*. Gate the drop on something the client can't read ahead of — a server-side release time, a separate private surface — and let publishing be merely necessary, never sufficient.

3. **"Drafts are just a naming convention."** The dot in `drafts.product-123` is an access-control boundary, not a prefix. Documents whose `_id` contains a dot are not returned to unauthenticated queries against a public dataset — which is why draft content *feels* safe and published content is not. Do not generalise the safety of drafts to the rest of the dataset.

4. **"We'll give the service a staging token so it can't reach production."** Two problems, both structural. Free gives you **2 datasets** total, and per-dataset scoping runs through **custom roles, which are an Enterprise feature** — free plans get Administrator and Viewer only. A "staging" token on a non-Enterprise plan can read production.

5. **"The token only writes a sync status, so the blast radius is small."** Sanity tokens are not field-scoped. A token that can write `syncStatus` on a product can rewrite that product's `price`. Sanity's own docs are blunt about it: *"Be extra careful with access tokens that grant write access to your data. Everyone with access to that token can delete all of your data."* The consequence for any service environment is a rule, not a preference: **no write token there, ever** — put the write behind a proxy or function that validates first, which is what Sanity itself recommends.

6. **"We'll spin up a dataset per environment."** The free plan includes **2 datasets**, and additional datasets on Growth are a **$999/dataset** add-on. Environment-per-dataset is a pricing decision, not a config decision — decide it before the branching strategy hardens around it.

7. **"Studio 6 will drop into our existing React app."** `sanity@6.12.0` declares peer dependencies `react: ^19.2.2` and `react-dom: ^19.2.2`, and `engines.node: >=22.12`. That is a *patch-level* React floor, not just "React 19" — a project pinned to 19.0 or 19.1 does not satisfy it. Check the runtime before scheduling the upgrade.

## Common Misconceptions

1. **"Headless means we own our content."** It means the rendering is yours. With Sanity, Contentful, Storyblok, and Prismic the datastore is the vendor's and an export is the only way out. With Strapi, Payload, Directus, and Tina the database (or repo) is genuinely yours and native tooling can read it. That split, not the API shape, is the real lock-in question.

2. **"Sanity is basically a database, so we can join across content."** GROQ's name promises graph-relational queries and it does follow references, but the store underneath is documents, not tables. There are no foreign keys, no referential integrity, and nothing stops a reference from dangling. Integrity is your schema's job and your code's job.

3. **"Strapi and Directus are the same category of thing."** They are opposites in the one way that matters. Strapi *creates and owns* the tables for the content types you define. Directus points at a database you already have — *"Your schema stays exactly as you built it, with full access and no abstraction layer in the way."* Pick Strapi to start from content; pick Directus to start from an existing schema.

4. **"It's open source, so we can build our product on it."** Check which open source. Payload and Strapi's community edition are MIT and Tina is Apache-2.0. Directus is now under the **Monospace Sustainable Core License (MSCL-1.0-GPL)**, which permits any purpose *other than a Competing Use* — offering the software to parties competing with Directus's own paid offering — and converts to GPL-3.0 four years after each version ships. Fine for internal use; a real constraint if the CMS *is* your product.

5. **"Payload is a hosted CMS like Sanity."** Payload installs into a new or existing Next.js app and runs in your codebase, with a Local API that hits the database in-process rather than over HTTP. It's closer to a framework than to a SaaS.

6. **"A CMS free tier is a smaller version of the paid tier."** Frequently it is a *differently shaped* product. Sanity's free datasets are public rather than merely smaller; Storyblok caps you at **one space** on Free *and* on the $99 Growth plan, so there is no staging environment at either price; Prismic's free tier allows **one user**. These change architecture, not just headroom.

## Further Reading

1. **[Keeping your data safe — Sanity](https://www.sanity.io/docs/content-lake/keeping-your-data-safe)** — the public-vs-private dataset definitions and the write-token warning quoted above.
2. **[Datasets — Sanity](https://www.sanity.io/docs/content-lake/datasets)** — what a dataset is and how private datasets differ from public ones.
3. **[Roles — Sanity](https://www.sanity.io/docs/content-lake/roles-concepts)** — confirms custom roles are Enterprise-only and lists the roles each plan gets.
4. **[HTTP auth — Sanity](https://www.sanity.io/docs/content-lake/http-auth)** — token types and the project scope of robot tokens.
5. **[Sanity pricing](https://www.sanity.io/pricing)** — free = 2 public-only datasets; Growth $15/seat/mo; extra datasets $999 each.
6. **[GROQ — Sanity](https://www.sanity.io/docs/groq)** — "Graph-Relational Object Queries" and the document/Content Lake framing.
7. **[`sanity` on the npm registry](https://registry.npmjs.org/sanity/latest)** — authoritative source for the Studio 6 peer dependencies (`react ^19.2.2`, `node >=22.12`).
8. **[Directus LICENSE](https://github.com/directus/directus/blob/main/license)** — the MSCL-1.0-GPL text, the Competing Use clause, and the four-year GPL-3.0 conversion.
9. **[Directus pricing](https://directus.com/pricing)** — Core (3 seats / 25 collections) through Team and Enterprise.
10. **[Strapi database configuration](https://docs.strapi.io/cms/configurations/database)** — the supported SQL engines and the explicit absence of MongoDB support.
11. **[Strapi self-hosted pricing](https://strapi.io/pricing-self-hosted)** — what the proprietary Enterprise edition gates versus the MIT community edition.
12. **[Payload database overview](https://payloadcms.com/docs/database/overview)** — the relational-vs-document tradeoff between the Drizzle and Mongoose adapters.
13. **[What is Payload](https://payloadcms.com/docs/getting-started/what-is-payload)** — the Next.js-native installation model and the Local API.
14. **[TinaCMS on GitHub](https://github.com/tinacms/tinacms)** — Apache-2.0, and the git-repo-as-datastore model.
15. **[Storyblok pricing](https://www.storyblok.com/pricing)** — the one-space limit on Starter and Growth.
16. **[Contentful free plan](https://www.contentful.com/help/admin/billing-subscription/contentful-free-plan/)** — 10 users, 2 locales, and the 10,000-record Starter Space cap.
17. **[Contentful data model](https://www.contentful.com/developers/docs/concepts/data-model/)** — content types, entries, and reference fields.
18. **[Prismic pricing](https://prismic.io/pricing)** — the single-user free tier and the $10/mo per-repository Starter plan.
