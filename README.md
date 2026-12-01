# Resource Optimizer

A dependency-aware task allocation optimizer. Given a set of tasks — each with a
cost, a value and a list of tasks it depends on — and a fixed budget, it picks the
subset of tasks that maximises total value without exceeding the budget, and
returns them in an order that respects every dependency.

This is a precedence-constrained variant of the **0/1 knapsack problem**, which is
NP-hard. The project implements and compares three ways of solving it:

| Algorithm | Type | Time | Space |
|---|---|---|---|
| Dynamic Programming | Exact | O(n · capacity) — pseudo-polynomial | O(n · capacity) |
| Branch & Bound (best-first) | Exact, with pruning | O(2ⁿ) worst case, far less in practice | O(2ⁿ) worst case |
| Greedy (value/cost ratio) | Heuristic | O(n log n) | O(n) |

Every data structure and algorithm is hand-written in TypeScript — no algorithm
libraries.

## How it works

1. **Build a dependency graph** from each task's `dependsOn` list (directed graph,
   adjacency list).
2. **Reject cycles** with a DFS-based cycle check using a stack.
3. **Topologically sort** the tasks with Kahn's algorithm using a queue.
4. **Load the ordered tasks** into a linked list pipeline.
5. **Run the chosen solver** — DP, Branch & Bound or Greedy.
6. **Filter the topological order** down to the selected tasks, so the execution
   order always satisfies the dependencies.

### Data structures

| Structure | Used for |
|---|---|
| `Graph` | Task dependencies (DAG) |
| `Stack` | DFS cycle detection |
| `Queue` | Kahn's topological sort |
| `LinkedList` | Ordered task pipeline fed to the solvers |
| `MaxHeap` | Priority queue for Branch & Bound, ordered by upper bound |
| `BinarySearchTree` | Indexing tasks by cost ("which tasks cost around X?") |

Supporting algorithms: stable merge sort (orders tasks by value/cost ratio for
Greedy and for the Branch & Bound bound) and binary search (cost lookups).

## Benchmarks

Random acyclic task sets, capacity = 2.5 × n. Generated with `npm run benchmark`;
raw data in [`docs/report/benchmark-results.json`](docs/report/benchmark-results.json).

| n | DP (ms) | Branch & Bound (ms) | Greedy (ms) | Greedy value vs optimum |
|---|---|---|---|---|
| 10 | 0.08 | 0.18 | 0.03 | 80 / 80 |
| 100 | 0.18 | 0.20 | 0.06 | 821 / 822 |
| 500 | 4.74 | 0.34 | 0.09 | 4448 / 4448 |
| 1,000 | skipped* | 8.51 | 0.30 | 8764 / 8764 |
| 5,000 | skipped* | 21.25 | 1.14 | 42732 / 42732 |

\* DP is skipped once `n × capacity` exceeds 2,000,000 table cells — the
pseudo-polynomial blow-up in practice.

**Takeaways**

- **DP** is exact and simple, but its table grows with the budget, so it only
  suits small capacities.
- **Branch & Bound** is also exact and, thanks to the heap-ordered search and
  fractional-knapsack bound, scales much further than DP.
- **Greedy** is the fastest by far and usually optimal or very close, but it can
  fall short (e.g. n = 100) because it has no optimality guarantee for 0/1
  knapsack.

## Web UI

A small React interface to enter tasks and dependencies, choose an algorithm,
and see the selected tasks, execution order, total value/cost, runtime and
operation count. It also has a cost lookup and the benchmark chart (Recharts).
"Load example scenario" fills in a sample project-portfolio problem.

## Getting started

```bash
npm install
npm start          # dev server at http://localhost:3005
```

| Command | What it does |
|---|---|
| `npm test` | Run the Vitest suite |
| `npm run typecheck` | Type-check with `tsc` |
| `npm run benchmark` | Regenerate the benchmark results |
| `npm run build` | Production build into `dist/` |

## Project structure

```
src/
  core/
    models/            Task and request/result types
    data-structures/   LinkedList, Stack, Queue, MaxHeap, BinarySearchTree, Graph
    algorithms/        sorting, searching, topological sort, DP, Branch & Bound, Greedy
    optimizer/         ResourceOptimizerService (the pipeline) and the cost index
    benchmark/         Benchmark runner
  components/          React UI components
docs/report/           Benchmark results
```

## Tests

Each data structure and algorithm has unit tests, including a hand-checkable
example where DP and Branch & Bound must reach the same optimum and Greedy must
not exceed it, plus edge cases: empty task list, zero capacity, a task larger
than the budget, and cyclic dependencies being rejected.

## Future work

- Multiple resource types (multi-dimensional knapsack)
- Metaheuristics such as simulated annealing or a genetic algorithm for very
  large inputs
