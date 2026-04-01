# Code Rewrite Practice

A single-page app for practicing coding patterns by rewriting reference implementations from memory. Built for interview prep.

## Features

- **59 snippets** across 8 categories: graphs, trees, sorting, patterns, DP, data structures, concurrency, distributed systems
- **Boilerplate starter code** — function signatures and hints without giving away the solution
- **Show/hide reference solution** side-by-side with your code
- **AI-powered code checking** via OpenRouter (uses Gemini 3 Flash) — auto-marks done on pass
- **Ask AI sidebar** — chat with an LLM tutor that knows the current snippet and your code
- **Key points** for each snippet — the critical things to remember
- **Progress tracking** — mark done, progress bar, persisted in localStorage
- **Editor features** — tab indent, auto-indent after `:`, Cmd+X to cut line, full undo/redo support
- **Light/dark mode**

## Usage

Just open `index.html` in a browser. No build step, no dependencies, no server.

For AI features (Check + Ask AI sidebar), paste an [OpenRouter API key](https://openrouter.ai/keys) into the input field. It's stored in localStorage.

## Categories

| Category | Snippets | Covers |
|---|---|---|
| Graph | 9 | BFS, DFS, Dijkstra, topo sort, union-find, Kruskal's, Bellman-Ford, flood fill |
| Tree | 7 | Traversals, iterative in-order, level-order, validate BST, LCA, max depth |
| Sorting | 4 | Merge sort, quicksort, heap sort, counting sort |
| Patterns | 13 | Binary search, two pointers, sliding window, prefix sum, monotonic stack, Kadane's, Floyd's, backtracking, sweep line |
| DP | 9 | Climbing stairs, house robber, coin change, LCS, edit distance, knapsack, LIS, word break, decode ways |
| Data Structures | 4 | Heap (heapq), LRU cache, trie, monotonic deque |
| Concurrency | 15 | threading (Lock, Event, Semaphore, Barrier, Condition), asyncio (tasks, queue, lock), multiprocessing (Pool, shared state, Pipe/Queue) |
| Distributed | 2 | Consistent hashing, ring AllReduce |

## Adding Snippets

Snippets are defined in the `snippets` array in `index.html`. Each snippet has:

```js
{
  title: "Name",
  category: "category",
  description: "What to implement",
  boilerplate: `# starter code shown in editor`,
  solution: `# reference solution`,
  keyPoints: ["point 1", "point 2"]
}
```

## License

MIT
