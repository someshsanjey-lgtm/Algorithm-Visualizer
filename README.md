# Algorithm Visualizer

An interactive, dependency-free visualizer for common sorting and pathfinding algorithms, built in vanilla JavaScript, HTML5, and CSS3 — no frameworks, no build step.

**Live logic, not just pretty animation** — every algorithm is implemented from scratch as a step-generator (not a canned animation), so the visualizer plays back the actual sequence of comparisons, swaps, and writes the algorithm performs.

## Features

### Sorting Visualizer
- Algorithms: Bubble Sort, Selection Sort, Insertion Sort, Merge Sort, Quick Sort, Heap Sort
- Live comparison / swap counters
- Adjustable array size (10–150 elements) and animation speed
- Real-time time and space complexity readout per algorithm

### Pathfinding Visualizer
- Algorithms: BFS, DFS, Dijkstra, A* (Manhattan-distance heuristic)
- Click-and-drag wall drawing; draggable start/end nodes
- Random maze generation
- Live visited-node count, path length, and shortest-path guarantee indicator

## Why these algorithms

Each algorithm is implemented as a **step generator** — the sort functions return an ordered list of `{type: 'compare' | 'swap' | 'overwrite' | 'sorted'}` events, and the pathfinding functions return actual visited-node order plus a `cameFrom` map for path reconstruction (the same technique used in real BFS/Dijkstra/A* implementations). The UI is a thin playback layer on top of genuine algorithm output, not a scripted animation.

## Run it

No build tools, no dependencies. Just open `index.html` in a browser, or serve it statically:

```bash
python3 -m http.server 8000
# visit http://localhost:8000
```

## Tech

Vanilla JavaScript (ES6+), CSS3 (custom properties, CSS Grid, Flexbox), no external libraries.

## Complexity Reference

| Algorithm | Time | Space | Notes |
|---|---|---|---|
| Bubble Sort | O(n²) | O(1) | |
| Selection Sort | O(n²) | O(1) | |
| Insertion Sort | O(n²) | O(1) | O(n) best case on nearly-sorted input |
| Merge Sort | O(n log n) | O(n) | Stable |
| Quick Sort | O(n log n) avg | O(log n) | O(n²) worst case |
| Heap Sort | O(n log n) | O(1) | Not stable |
| BFS | O(V + E) | O(V) | Guarantees shortest path (unweighted) |
| DFS | O(V + E) | O(V) | Does not guarantee shortest path |
| Dijkstra | O((V+E) log V) | O(V) | Guarantees shortest path |
| A* | O((V+E) log V) | O(V) | Guarantees shortest path; fewer nodes explored via heuristic |
