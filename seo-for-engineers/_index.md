# SEO for Engineers

> A ladder from how search engines actually work up to running a migration without losing rankings.

## The ladder

1. [What a Search Engine Actually Does](./lessons/L01-what-a-search-engine-actually-does.md) — Search is a five-stage pipeline — discovery, crawling, rendering, indexing, ranking — and the first engineering reflex worth building is asking which stage failed before proposing any fix.
2. [URLs, Status Codes, and Redirects](./lessons/L02-urls-status-codes-and-redirects.md) — The HTTP response as the crawler-facing API: what every status code does to indexing, the 10-hop redirect limit, soft 404s, and URL design as a stability contract.
3. [What the Crawler Sees — Source vs Rendered DOM](./lessons/L03-what-the-crawler-sees.md) — Crawling, rendering and indexing are three distinct stages with a queue in between; if your content, links, or metadata only exist after JavaScript runs, you're betting on that queue.
4. [L04 — Rendering Architecture Through an SEO Lens](./lessons/L04-rendering-architecture-through-an-seo-lens.md) — CSR, SSR, SSG and incremental regeneration judged by what reaches the first response — plus the concrete Next.js 16 and Astro 7.x surfaces an engineer touches.
5. [Canonicalisation and Duplicate URLs](./lessons/L05-canonicalisation-and-duplicate-urls.md) — Why one page becomes many URLs, Google's canonicalisation signal hierarchy, rel=canonical as a hint rather than a directive, and the classic self-inflicted anti-patterns.
6. [The Access-Control Layer — robots.txt, Sitemaps, and Robots Directives](./lessons/L06-robots-sitemaps-and-directives.md) — The three mechanisms that decide fetching, indexing and discovery — and the Disallow-hides-noindex trap that is the defining engineer error in this field.
7. [Metadata, Open Graph, and Structured Data](./lessons/L07-metadata-open-graph-and-structured-data.md) — The machine-readable description layer: titles and descriptions as engineering surfaces, Open Graph unfurls, JSON-LD against schema.org v30.0, and which rich results still exist in 2026.
8. [L08 — Architecture: Internal Linking, Pagination, and International URL Clusters](./lessons/L08-architecture-linking-pagination-and-hreflang.md) — The site as a crawlable graph: click depth, orphans, pagination and faceted combinatorics, and hreflang clusters where a missing return link silently voids everything.
9. [Measurement, and Core Web Vitals in Proportion](./lessons/L09-measurement-and-core-web-vitals-in-proportion.md) — Search Console as the pipeline's source of truth, server logs for crawler behaviour, CrUX field data vs Lighthouse lab — and an honest account of how small the CWV ranking input really is.
10. [L10 — Migrations, Risk, and Knowing What Not to Do](./lessons/L10-migrations-risk-and-knowing-what-not-to-do.md) — Moving a site without losing rankings, holding the ownership boundary against requests markup cannot fix, and auditing your own beliefs for expiry dates.

## Reference

- [Rubric](./rubric.md)
- [Concepts](./concepts.md)
- [Dictionary](./dictionary.md)
- [Tools](./tools.md)
- [Debug](./debug.md)
- [High-Level Lesson](./high-level-lesson.md)
