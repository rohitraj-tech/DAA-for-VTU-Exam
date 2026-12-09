# Algorithm validation plan

Compile each source independently and record compiler version, warnings and results. Test empty or minimum inputs where supported, normal cases and boundaries. Review fixed-size arrays and input validation before accepting untrusted input.

Suggested cases:

- Sorting: already sorted, reverse order, repeated values.
- Shortest paths: disconnected graph, multiple routes, zero-weight edges where supported; Dijkstra requires nonnegative weights.
- Spanning trees: connected weighted graph; disconnected graph handling.
- Backtracking: satisfiable and unsatisfiable cases.
- Knapsack: capacity zero, single item, items exceeding capacity.

Compare small inputs with a trusted reference implementation. Record actual outcomes rather than claiming all cases pass.
