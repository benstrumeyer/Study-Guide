# URL as State

> The URL is state.

A 10-rung ladder from beginner to mastery.

- [Rate yourself](./rubric.md)
- [The route up (concepts)](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-level lesson (mobile mini-course)](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|--------------|
| 1 | [Why the URL Is State](./lessons/L01-url-is-state.md) | Reframe the URL as a serializable snapshot of the view, and use the paste test to sort which state belongs in the URL vs. in memory. |
| 2 | [Anatomy of a URL: Path, Query, and Hash](./lessons/L02-url-anatomy.md) | Decompose a URL into origin, path, query, and hash, and learn what each compartment is conventionally for. |
| 3 | [Reading and Writing URL State by Hand](./lessons/L03-read-write-url-state.md) | Read and build URL state with window.location, URLSearchParams, and encodeURIComponent — and avoid the full-reload trap. |
| 4 | [pushState vs. replaceState and the Back Button](./lessons/L04-pushstate-vs-replacestate.md) | Change the URL without reloading via the History API, and choose push vs. replace so the back button behaves correctly. |
| 5 | [Serialization: Query Params vs. Path Segments](./lessons/L05-serialization-query-vs-path.md) | Decide where state lives (path vs. query) and how to serialize booleans, arrays, and nested state into a canonical, readable URL. |
| 6 | [Syncing URL and Component State Without Loops](./lessons/L06-sync-without-loops.md) | Break the URL-state-URL feedback loop by crowning the URL as the single source of truth and guarding or debouncing any write-back. |
| 7 | [The Full Vocabulary of Screen State in the URL](./lessons/L07-screen-state-vocabulary.md) | Give every surface an address — tabs, sort, pagination, selection, drawers, wizard steps, and modals — deciding push-vs-replace and merging slices without clobbering. |
| 8 | [Deep Linking and Restoring Application State](./lessons/L08-deep-linking-restore.md) | Rebuild a full view from a cold-loaded URL, fetching what it implies and defaulting or falling back on every missing or invalid param. |
| 9 | [SSR, Hydration, and the URL as the Server's Only Input](./lessons/L09-ssr-hydration-url.md) | Render on the server from the request URL alone, derive initial state identically on both sides to avoid hydration mismatch, and reap canonical-URL SEO and caching. |
| 10 | [Robustness, Validation, and URL-State Architecture](./lessons/L10-url-state-architecture.md) | Treat the URL as an untrusted public API — validate, version, canonicalize, and manage length — and architect a whole app where every screen is a pasteable link. |
