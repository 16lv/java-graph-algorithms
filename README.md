# java-graph-algorithms

Java 21 implementations of core graph algorithms, sorting, dynamic programming, and data structures written without external algorithm libraries.

## What's implemented

- `IndexedMinHeap<K>`: binary min-heap with a key-to-index map for `O(log V)` `insertOrDecreaseKey()`, `updatePriority()`, `remove()`, and `peekMin()`. Rejects `NaN` and infinite priorities.
- `GraphAlgorithms`: BFS, DFS, Dijkstra, Bellman-Ford (negative weights and reachable negative-cycle detection), Kahn topological sort, and Kruskal MST.
- `DisjointSetUnion`: union-find with path compression, union by rank, and `componentSize()`.
- `LruCache<K, V>`: `O(1)` `get`/`put`/`remove` using a `HashMap` and doubly-linked list with sentinel head/tail nodes, plus a `keysMostRecentFirst()` snapshot.
- `SortingAndSelection`: iterative bottom-up MergeSort, QuickSort (recurses on the smaller partition to cap stack depth at `O(log N)`), binary search, `lowerBound`, and QuickSelect.
- `DynamicProgramming`: space-reduced Levenshtein edit distance, 0/1 Knapsack, and LCS using rolling 1D arrays.

## Running tests and benchmarks

Requires Java 21 and Maven 3.9+.

```bash
mvn -B test
mvn -B -q compile exec:java -Dexec.mainClass="agency.shss7.algolab.benchmark.BenchmarkRunner"
```

## Notes

- `GraphAlgorithms.Edge` rejects negative, `NaN`, and infinite weights; use `SignedEdge` with `bellmanFord()` when edges can be negative.
- `LruCache` is single-threaded by design, so wrap it if sharing across threads.
