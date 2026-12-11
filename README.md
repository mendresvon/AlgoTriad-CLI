# AlgoTriad-CLI

A menu-driven Python console app that runs binary search, quicksort, and Dijkstra's shortest path on input you choose or on built-in examples.

[Download for macOS](https://github.com/mendresvon/AlgoTriad-CLI/releases/latest) · [Portfolio](https://von-mendres-portfolio.vercel.app)

## Context

I wrote this for the Algorithms course in the CSIE department at Southern Taiwan University of Science and Technology (STUST). The assignment asked for two divide-and-conquer algorithms and one greedy algorithm behind a single interactive program, with a course header on every screen so the grader can match each run to a student.

## How it works

`main.py` opens a menu loop. Each option clears the screen, prints the course header, runs one demo, and waits for Enter before going back to the menu.

| Option | Algorithm | What you see | Time complexity |
| :--- | :--- | :--- | :--- |
| 1 | Binary search | Whether the target is in the list, its index, and how many comparisons it took | O(log n) |
| 2 | Quicksort | The list before and after an in-place sort | O(n log n) average, O(n²) worst |
| 3 | Dijkstra | Shortest distance and route from a start node to every other node | O((V + E) log V) |

Each demo has a default list or start node, so the only thing you have to type is the binary search target. Dijkstra runs on a six-node campus map, where A is the CSIE building and F is the main gate. Starting from A, it prints:

```text
Target Landmark              | Shortest Distance | Path
---------------------------------------------------------------------------
A (CSIE Department)          | 0                 | A
B (Library)                  | 3                 | A -> C -> B
C (Assembly Hall)            | 2                 | A -> C
D (Gymnasium)                | 8                 | A -> C -> B -> D
E (Student Center)           | 10                | A -> C -> B -> D -> E
F (Main Gate)                | 13                | A -> C -> B -> D -> E -> F
```

The direct edge from A to B costs 4, so the route through C (2 + 1) shows the greedy relaxation working.

## Engineering notes

- **Binary search sorts first if it has to.** If you enter an unsorted list, the program says so, sorts it, and shows the sorted list before searching, so the index it reports matches the list you see.
- **Quicksort uses Lomuto partitioning with the first element as the pivot.** It sorts in place and recurses on both sides of the pivot. Already-sorted input is the worst case for this pivot choice, and the docstring says so.
- **Dijkstra uses `heapq` with lazy deletion.** Stale queue entries are skipped when popped instead of being removed early. Each node keeps its full path, so the table can print routes without a separate backtracking step.
- **Bad input doesn't crash the menu.** Non-numeric entries, empty lists, unknown menu options, and unknown start nodes all re-prompt. Ctrl+C exits cleanly without a traceback.
- **14 unit tests** in `test_main.py` cover empty and single-element lists, duplicates, boundary targets, reverse-sorted input, and an unreachable node in Dijkstra.

## Project layout

```text
main.py            Interactive app: menu loop, input parsing, and all three algorithms
test_main.py       Unit tests for the algorithms in main.py
binary_search.py   Standalone version of each algorithm with a small demo,
quick_sort.py      written to be read on its own
dijkstra.py
AlgoTriad.spec     PyInstaller recipe for the standalone executable
```

## Running locally

You need Python 3.9 or newer. There are no third-party dependencies.

```bash
python3 main.py
python3 -m unittest test_main.py
```

To build the standalone executable yourself (it lands in `dist/`):

```bash
pip install pyinstaller
pyinstaller AlgoTriad.spec
```

## Status & boundaries

Finished course assignment. The prebuilt binary on the Releases page is for Apple Silicon Macs only. On other platforms, run it with Python or build it with the spec above. The graph is hard-coded, so to try other networks you have to edit `CAMPUS_GRAPH` in `main.py`.
