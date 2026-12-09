# Algorithm Lab — Design and Analysis of Algorithms

A collection of 13 academic C algorithm source files for studying problem-solving techniques and revising data structures and algorithms.

## Coverage

| Area | Examples |
|---|---|
| Sorting | Merge sort, quick sort, selection sort |
| Graph algorithms | Dijkstra, Floyd, Warshall, Prim, Kruskal, topological ordering |
| Optimization | Knapsack, greedy approximation |
| Backtracking | N-Queens, subset sum |

## Run a program

The original source files do not have C extensions. Compile one at a time using a C compiler, for example:

```bash
gcc -x c Dijkstra -o dijkstra
./dijkstra
```

On Windows, use a C compiler such as GCC via MSYS2. Supply input according to the chosen program.

## Learning goals

Trace each implementation manually, identify its invariants and edge cases, and compare algorithmic complexity. These are academic implementations, not a production algorithm library. Compilation and correctness across all inputs have not been established.

See [validation plan](docs/QUALITY.md) for next steps.
