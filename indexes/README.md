---
title: Index Architecture — Study Guide Index
type: index
status: canonical
created: 2026-06-14
tags:
  - type/index
  - topic/data-structures
  - topic/databases
  - status/canonical
---

# Index Architecture — Study Guide

This folder contains a deep, code-level walkthrough of how database and search indexes work internally — from on-disk structures to the exact function call chains that power reads and writes. The goal is to build a mental model precise enough to reason about query planners, write amplification, and compaction strategies without having to read source code.

## Files

- [overview.md](./overview.md) — What an index is, the two families (ordered vs hash), and where they live in the stack
- [btree.md](./btree.md) — B-Tree and B+ Tree internals: node anatomy, the split/merge lifecycle, and the full read/write call chains
- [lsm.md](./lsm.md) — Log-Structured Merge Tree: MemTable → SSTable pipeline, compaction strategies, Bloom filters, and the full function-level write path
- [hash-indexes.md](./hash-indexes.md) — In-memory hash maps, extendible hashing, and the write-ahead log coupling
- [inverted-index.md](./inverted-index.md) — Full-text search: tokenization pipeline, posting lists, scoring functions, and segment merging
- [query-planner.md](./query-planner.md) — How a query planner decides which index to use: cost estimation, selectivity, and index intersection
- [concurrency.md](./concurrency.md) — Latching, lock coupling (crabbing), MVCC snapshots, and how indexes stay consistent under concurrent writers

## How to read this

Each file alternates between concept paragraphs and function-name call chains written in pseudocode prose form (no runnable snippets — functions are named precisely but described in English). Read linearly through btree.md and lsm.md first; the other files reference those concepts.
