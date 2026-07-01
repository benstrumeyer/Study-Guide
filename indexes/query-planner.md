---
title: Query Planner and Index Selection
type: note
status: canonical
created: 2026-06-14
tags:
  - type/note
  - topic/databases
  - topic/query-planning
---

# Query Planner and Index Selection

## The Planner's Job

The query planner sits between the SQL parser and the executor. Given a logical query — "find all rows in table T where column A = 5 and column B > 10" — it must produce a **physical plan**: a tree of operators (scan, join, sort, aggregate) with concrete implementations chosen. The most consequential choice for single-table queries is: which access method to use?

In PostgreSQL this is handled by `make_one_rel(root, joinlist)` → `set_base_rel_pathlists(root)` → `create_index_paths(root, rel)`. In SQL Server it's the **access path selection** phase. In MySQL InnoDB it's `ha_innobase::records_in_range` driving the optimizer cost model. The names differ but the logic is isomorphic.

## Statistics and Selectivity

The planner cannot know at planning time exactly how many rows a predicate will return — that would require executing the query. Instead it estimates using **statistics**.

`ANALYZE` (PostgreSQL) / `UPDATE STATISTICS` (SQL Server) populates the `pg_statistic` catalog table by calling `std_typanalyze(VacAttrStats*)` for each column, which samples the table with `acquire_sample_rows(relation, elevel, rows, targrows, totalrows, totaldeadrows)`. For each sampled column it computes:

- `stanullfrac` — fraction of NULLs
- `stadistinct` — estimated number of distinct values (negative means it's a fraction of total rows)
- `stavalues1` — a sorted array of the most common values (`MCVList`)
- `stafreqs1` — frequencies of those most common values
- `stabounds` — a histogram of value distribution for range queries

Given a predicate `A = 5`, `eqsel(root, operatorOID, args, varRelid)` is called. It calls `get_variable_numdistinct(varData)` and `get_attstatsslot` to retrieve the MCV list. If 5 appears in the MCV list, its stored frequency is the selectivity. If not, the fraction `(1 - sum(MCV_freqs)) / (num_distinct - num_MCVs)` is used as an estimate.

For a range predicate `B > 10`, `scalargtsel` calls `ineq_histogram_selectivity` which binary-searches the column's histogram bounds array to find what fraction of the histogram lies above 10.

The combined selectivity of two independent predicates is `sel_A * sel_B` (a simplification that breaks down with correlated columns, motivating extended statistics via `CREATE STATISTICS`).

## Cost Estimation

Once selectivity is known, the planner computes the **estimated cost** of each access path.

For a **sequential scan**: `cost_seqscan(path, root, baserel, param_info)` sets `startup_cost = 0` and `run_cost = seq_page_cost * baserel->pages + cpu_tuple_cost * baserel->rows`. `seq_page_cost` defaults to 1.0 (the baseline unit). `cpu_tuple_cost` defaults to 0.01.

For an **index scan**: `cost_index(path, root, loop_count)` sets `startup_cost = index->tree_height * index_page_cost`. The `run_cost` has two components: `index_pages_fetched * random_page_cost` for the index page accesses, plus `heap_pages_fetched * random_page_cost` for the table page accesses. `random_page_cost` defaults to 4.0 — four times the cost of a sequential page — reflecting seek latency on spinning disks. (On SSDs this ratio is often reduced to 1.1–2.0 via `SET random_page_cost = 1.1`).

The number of index pages fetched is estimated as `index->pages * selectivity`. The number of heap pages fetched uses `index_pages_fetched` correlated with the heap's physical layout — the `correlation` statistic (stored in `pg_stats.correlation`) measures whether the index order and heap order match. High correlation means the heap fetches are clustered; low correlation means random I/O.

`cost_bitmap_heap_scan` is a third option: fetch all matching TIDs from the index into a bitmap (sorted by page), then fetch heap pages in page order. This amortizes random I/O when selectivity is moderate (say, 1%–10%).

## Choosing a Plan

`make_one_rel` assembles all candidate paths for the base relation, passes them to `add_path(rel, new_path)` which prunes dominated paths (a path P1 dominates P2 if P1 has lower cost at every startup/run cost dimension), and returns the cheapest paths. `set_cheapest(rel)` selects `cheapest_total_path` and `cheapest_startup_path`.

For multi-predicate queries, **index intersection** is considered: `GenerateBitmapOrPaths` and `create_bitmap_and_path` construct plans that AND together bitmaps from two separate index scans. This is cheaper than a sequential scan if the combined selectivity is low enough.

For queries with `ORDER BY` matching an index's sort order, an index scan avoids an explicit sort. `pathkeys_contained_in(index_pathkeys, query_pathkeys)` checks this, and if true the index path gets a significant cost advantage because `cost_sort` is zeroed out.

## Index-Only Scans

If all columns referenced by the query (in SELECT, WHERE, and ORDER BY) are present in the index, the executor never needs to fetch the heap row at all. `check_index_only(baserel, index)` verifies this. The cost is then purely the index page cost — `heap_pages_fetched` drops to near zero (modulo visibility checks via the visibility map). PostgreSQL's visibility map (`visibilitymap_get_status(rel, block)`) marks pages where all tuples are known visible to all transactions; an index-only scan can skip heap fetches for those pages entirely.
