# Interview Algorithms

[![CI](https://github.com/luangrezende/interview-algorithms/actions/workflows/ci.yml/badge.svg)](https://github.com/luangrezende/interview-algorithms/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Algorithm and data-structure implementations in C# for technical interview practice, with an interactive console menu that runs each category and prints execution times.

A real run of three demos (`Stopwatch` timings from one machine, so your numbers will differ):

```console
1. Fibonacci Series
Recursive Fibonacci(45): 1134903170
Recursive Time: 5398.7343 ms
DP Fibonacci(45): 1134903170
DP Time: 0.217 ms
Optimized Fibonacci(45): 1134903170
Optimized Time: 0.0597 ms

2. Knapsack Problem
Maximum value in knapsack: 220
Execution Time: 0.4454 ms

3. Binary Search
Target 4951 found at index: 4999
Execution Time: 0.0807 milliseconds
```

## What it does

- Implements nine categories of algorithms, each in its own folder (table below).
- Runs every demo in a chosen category from a console menu; individual algorithms cannot be picked.
- Times most demos with `Stopwatch`, which shows relative differences, not rigorous benchmarks.
- Notes time complexity in code comments only for the Fibonacci variants and the naive and KMP string matchers.

| Category | Algorithms |
|---|---|
| Sorting | Bubble, Selection, Insertion, Merge, Quick, Heap |
| Searching | Linear, Binary |
| Dynamic programming | Fibonacci (recursive, DP, space-optimized), knapsack (DP, optimized) |
| Graphs | DFS, BFS, Dijkstra |
| Trees | Binary search tree |
| Strings | Naive matching, KMP, Rabin-Karp |
| Greedy | Activity selection, fractional knapsack, Huffman coding |
| Backtracking | N-Queens, Sudoku solver |
| LeetCode-style | Two Sum, median of two sorted arrays, longest substring without repeating characters, determine if string halves are alike |

"Determine if string halves are alike" is in `leetCode/` but is not wired into the menu.

## Quick start

Requires the .NET 10 SDK.

```bash
git clone https://github.com/luangrezende/interview-algorithms.git
cd interview-algorithms/interview-algorithms
dotnet run
```

Enter 1 to 9 to run a category, or `q` to quit. The menu needs an interactive terminal: it calls `Console.Clear` and `Console.ReadKey`, which fail when input is redirected.

## Project structure

The solution and the single console project (`net10.0`) are in the nested `interview-algorithms/` folder.

```text
interview-algorithms/
├── interview-algorithms.sln
├── interview-algorithms.csproj
├── Program.cs            # console menu
├── sorting/              # includes core/Builders.cs (array generators)
├── searching/
├── dynamicProgramming/
├── graphs/
├── trees/
├── strings/
├── greedy/
├── backtracking/
├── leetCode/
└── types/                # custom array type
```

## What it does not do

- It has no unit tests. The CI workflow runs `dotnet test`, but there is no test project, so that step has nothing to run.
- It is not a benchmark suite: each demo is timed once with `Stopwatch`.

## Development

From the repository root:

```bash
dotnet build interview-algorithms/interview-algorithms.sln
```

CI (`.github/workflows/ci.yml`) restores, builds in Release and runs `dotnet test` on .NET 10 for pushes and pull requests to `main`.

## License

MIT. See [LICENSE](LICENSE).
