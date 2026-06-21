# 📚 The Complete DSA Handbook — Python-First

> A single, synthesized knowledge base for **interview preparation**, **competitive programming**, and **long-term mastery**. Python-first, beginner → advanced. Each file = one topic, same 14-section structure throughout.

**Roadmap progress**

| # | Topic | Status |
|---|-------|--------|
| 01–05 | Big-O · Recursion · Arrays · Strings · Hashing | ✅ done |
| 06–09 | Linked Lists · Stacks · Queues · Deques | ✅ done |
| 10–13 | Heaps · Trees · BST · Balanced Trees | ✅ done |
| 14–16 | Tries · Segment Trees · Fenwick Trees | ✅ done |
| 17 | Graphs | ✅ done |
| **18** | **Breadth-First Search (BFS)** | ✅ **this file** |
| 19 | Depth-First Search (DFS) | ⬜ next (type `CONTINUE`) |
| 20–37 | … (Topological Sort → Mathematical Algorithms) | ⬜ |

---

# Topic 18 — Breadth-First Search (BFS)

> Explore a graph in **waves of increasing distance** from a source — all vertices one step away, then two, then three — using a **FIFO queue**. The headline guarantee: in an **unweighted** graph, BFS finds the **shortest path** (fewest edges) to every reachable vertex. It's the engine behind "minimum number of steps/moves," level-order processing, "nearest" queries (often **multi-source**), and grid/maze/state-space search. Its data structure is the queue (Topic 08); its shortest-path property is *why* a queue and not a stack.

---

## 1. What Is It?

### Formal definition
**Breadth-First Search** is a graph traversal that visits vertices in **non-decreasing order of their distance from a source**: it fully explores all vertices at distance 1 before any at distance 2, all at distance 2 before any at distance 3, and so on. It uses a **first-in-first-out (FIFO) queue** to hold the current "frontier." In an unweighted graph, the order of first discovery is the order of **shortest distance**.

### Intuition
Drop a stone in a pond: **ripples spread outward** in concentric rings. BFS does exactly this from the source vertex — it touches everything one edge away, then everything two edges away, and so on. Because it always expands the **closest** unexplored vertex next (the queue serves the oldest frontier vertex first), the first time it reaches any vertex is along a **shortest route**.

### Real-world analogy
- **Ripples in a pond** spreading from where the stone landed.
- **Viral spread:** who's infected after 1 day, after 2 days, after 3 — outward in waves.
- **"Six degrees of separation":** find the shortest chain of acquaintances between two people.
- **GPS "nearest gas station":** expand outward until you hit the closest one.

### Why it exists
1. **Shortest paths in unweighted graphs** — BFS gives the **minimum number of edges/steps** from a source to every vertex, which DFS cannot.
2. **Level-by-level processing** — "do something with each layer" (tree level order, layers of a network, zigzag) falls out naturally.
3. **"Nearest" / "minimum moves"** — closest exit, fewest transformations, minimum knight moves — all are shortest-path-in-an-(implicit)-graph.
4. **Multi-source spreading** — fires, flooding, rotting, "distance to nearest X" expand from many sources simultaneously, which BFS handles by seeding all sources at distance 0.

---

## 2. Core Theory

### 2.1 The engine: a FIFO queue and a "frontier"
BFS keeps a **queue** of discovered-but-not-yet-expanded vertices (the **frontier**). Repeatedly: **dequeue** a vertex, **process** it, and **enqueue its undiscovered neighbors**. Because a queue serves the **oldest** vertex first, BFS finishes all distance-`k` vertices before starting distance-`k+1` — the FIFO order *is* the distance order. (A stack would dive deep instead — that's DFS, Topic 19.)

### 2.2 The standard algorithm
```
BFS(start):
  visited = {start}              # mark on enqueue (see 2.4)
  queue   = [start]
  while queue not empty:
      node = dequeue()
      process(node)
      for each neighbor of node:
          if neighbor not visited:
              mark neighbor visited
              enqueue(neighbor)
```

### 2.3 THE key property — shortest paths in unweighted graphs
In an **unweighted** graph (every edge "costs" 1), BFS discovers each vertex in order of its **shortest distance** from the source, so the **first time** a vertex is reached is along a **shortest path** (fewest edges). This is the single most important fact about BFS and the reason it answers "minimum number of steps" problems. The proof rests on a queue invariant: the queue always holds vertices in non-decreasing distance order, spanning at most two adjacent layers (§11.1). **⚠️ This only holds for unweighted (or equal-weight) graphs** — with varying edge weights you need **Dijkstra** (Topic 22).

### 2.4 Mark visited on **enqueue**, not dequeue (critical)
Mark a vertex visited **the moment you enqueue it**, not when you dequeue it. If you wait until dequeue, several of a vertex's neighbors can each enqueue it before it's processed — causing **duplicate queue entries**, wasted work, and (with distance tracking) potential errors. Marking on enqueue guarantees **each vertex enters the queue exactly once**.

### 2.5 Level-by-level processing
To handle one **entire layer** at a time (all vertices at the current distance), **snapshot `level_size = len(queue)`** at the top of each outer iteration and dequeue exactly that many before moving on. This powers level-order traversal, **minimum depth**, **zigzag**, **right-side view**, and "how many steps" counting (each completed layer = one step).

### 2.6 Multi-source BFS
When you need the distance from each vertex to the **nearest of many sources**, **seed the queue with *all* sources at distance 0** before the loop. They expand **simultaneously**, so each vertex is first reached by its closest source. This solves "rotting oranges" (time until all rot), "01 Matrix" (distance to nearest 0), "walls and gates," and "nearest exit" — all in a single O(V+E) sweep.

---

## 3. Visual Understanding

### 3.1 BFS spreads in waves of increasing distance
```
distance:        2 2 2 2 2
               2 1 1 1 1 1 2
               2 1   S   1 2      S is distance 0; its neighbors distance 1;
               2 1 1 1 1 1 2      their new neighbors distance 2; ...
                 2 2 2 2 2        ALL of layer k finishes before layer k+1
like ripples expanding from a stone dropped at S
```

### 3.2 Queue + visited evolution (graph: S-A, S-B, A-C, B-C, C-D)
```
queue:[S]      visited{S}          pop S → enqueue A,B          dist S=0
queue:[A,B]    visited{S,A,B}      pop A → enqueue C            dist A=1,B=1
queue:[B,C]    visited{S,A,B,C}    pop B → C already visited
queue:[C]                          pop C → enqueue D            dist C=2
queue:[D]                          pop D → done                 dist D=3
visit order: S, A, B, C, D      distances: {S:0, A:1, B:1, C:2, D:3}
```

### 3.3 Level-by-level (snapshot the layer size)
```
         S          level 0: [S]            (len(queue)=1 → pop 1)
        / \         level 1: [A, B]         (len(queue)=2 → pop 2)
       A   B        level 2: [C, D, E]      (len(queue)=3 → pop 3)
      /|   |
     C D   E
each "level" = all vertices at the same distance; # levels − 1 = max distance
```

### 3.4 Multi-source BFS — distance to the nearest 0 (01 Matrix)
```
grid (0 = source):          BFS from ALL zeros at once →   distance to nearest 0:
0 0 0                                                       0 0 0
0 1 0                                                       0 1 0
1 1 1                                                       1 2 1
seed every 0 at distance 0 → expand together → each cell = dist to CLOSEST source
```

---

## 4. Python Implementation

### 4.1 Beginner — basic BFS traversal

```python
from collections import deque

def bfs(graph, start):
    visited = {start}                 # mark on ENQUEUE
    queue = deque([start])
    order = []
    while queue:
        node = queue.popleft()        # FIFO → distance order
        order.append(node)
        for nbr in graph[node]:
            if nbr not in visited:
                visited.add(nbr)      # mark when enqueuing (NOT when dequeuing)
                queue.append(nbr)
    return order
```

### 4.2 Interview — distances, shortest-path reconstruction, level order

```python
from collections import deque

# (A) Shortest DISTANCES from a source (number of edges) in an unweighted graph
def bfs_distances(graph, start):
    dist = {start: 0}
    queue = deque([start])
    while queue:
        node = queue.popleft()
        for nbr in graph[node]:
            if nbr not in dist:                 # 'dist' doubles as 'visited'
                dist[nbr] = dist[node] + 1      # one more edge from node
                queue.append(nbr)
    return dist

# (B) Reconstruct an actual SHORTEST PATH via parent pointers
def shortest_path(graph, start, target):
    if start == target:
        return [start]
    parent = {start: None}
    queue = deque([start])
    while queue:
        node = queue.popleft()
        for nbr in graph[node]:
            if nbr not in parent:
                parent[nbr] = node
                if nbr == target:               # found → walk parents back
                    path, cur = [], target
                    while cur is not None:
                        path.append(cur); cur = parent[cur]
                    return path[::-1]
                queue.append(nbr)
    return None                                 # unreachable

# (C) LEVEL-ORDER: process one full layer per outer iteration
def level_order(graph, start):
    visited, queue, levels = {start}, deque([start]), []
    while queue:
        level = []
        for _ in range(len(queue)):             # snapshot this layer's size
            node = queue.popleft()
            level.append(node)
            for nbr in graph[node]:
                if nbr not in visited:
                    visited.add(nbr)
                    queue.append(nbr)
        levels.append(level)
    return levels
```
**Why each piece:** `dist`/`parent` dicts double as the `visited` set (presence = discovered); reconstruction backtracks parent pointers from `target` to `start`; the `for _ in range(len(queue))` snapshot is what separates one layer from the next.

### 4.3 Optimized — multi-source & grid BFS (the common interview forms)

```python
from collections import deque

# MULTI-SOURCE BFS on a grid (e.g., 01 Matrix / Rotting Oranges / Walls and Gates)
def multi_source_bfs(grid, is_source, is_open):
    rows, cols = len(grid), len(grid[0])
    dist = [[-1] * cols for _ in range(rows)]
    q = deque()
    for r in range(rows):                       # SEED all sources at distance 0
        for c in range(cols):
            if is_source(grid[r][c]):
                dist[r][c] = 0
                q.append((r, c))
    while q:
        r, c = q.popleft()
        for dr, dc in ((1,0),(-1,0),(0,1),(0,-1)):
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols and dist[nr][nc] == -1 \
               and is_open(grid[nr][nc]):
                dist[nr][nc] = dist[r][c] + 1     # one wave further from nearest source
                q.append((nr, nc))
    return dist

# Single-source SHORTEST PATH length on a grid (treat the grid as an implicit graph)
def grid_shortest(grid, start, target, blocked):
    rows, cols = len(grid), len(grid[0])
    q = deque([(start, 0)])                      # (cell, steps)
    seen = {start}
    while q:
        (r, c), d = q.popleft()
        if (r, c) == target:
            return d
        for dr, dc in ((1,0),(-1,0),(0,1),(0,-1)):
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols and (nr, nc) not in seen \
               and not blocked(grid[nr][nc]):
                seen.add((nr, nc))
                q.append(((nr, nc), d + 1))
    return -1                                    # no path
```

### 4.4 Optimized — bidirectional BFS (meet in the middle)

```python
# Search from BOTH ends; halves the explored depth → O(b^(d/2)) instead of O(b^d).
def bidirectional_bfs(graph, start, target):
    if start == target:
        return 0
    front, back, seen, steps = {start}, {target}, {start, target}, 0
    while front and back:
        if len(front) > len(back):              # always expand the SMALLER frontier
            front, back = back, front
        steps += 1
        nxt = set()
        for node in front:
            for nbr in graph[node]:
                if nbr in back:                 # frontiers met → shortest length
                    return steps
                if nbr not in seen:
                    seen.add(nbr); nxt.add(nbr)
        front = nxt
    return -1
```

### 4.5 Python tricks & gotchas

| Pattern / pitfall | Note |
|---|---|
| `collections.deque` + `popleft()` | the FIFO queue — O(1) both ends (never `list.pop(0)`) |
| **mark visited on ENQUEUE** ⚠️ | marking on dequeue → duplicate enqueues, wrong distances |
| `dist`/`parent` dict as `visited` | presence in the dict = discovered (no separate set needed) |
| `for _ in range(len(queue))` | snapshot the layer size for level-by-level processing |
| **multi-source: seed all sources** | enqueue every source at distance 0 *before* the loop |
| grid neighbors via a `DIRS` tuple | treat the grid as an implicit graph (Topic 17) |
| **BFS on a *weighted* graph** ⚠️ | does **not** give shortest paths → use **Dijkstra** (22) |
| bidirectional BFS | expand the smaller frontier each step; stop when frontiers intersect |
| return path: backtrack `parent` | from `target` to `start`, then reverse |

---

## 5. Complexity Analysis

| Setting | Time | Space | Why |
|---|---|---|---|
| BFS, adjacency **list** | **O(V + E)** | O(V) | each vertex enqueued/dequeued once; each edge scanned once (twice undirected); queue + visited O(V) |
| BFS, adjacency **matrix** | **O(V²)** | O(V) | finding a vertex's neighbors scans a full row (O(V)) |
| BFS on a **grid** (R×C) | **O(R·C)** | O(R·C) | each cell visited once, O(1) neighbors |
| **Multi-source** BFS | **O(V + E)** | O(V) | still one pass; multiple seeds don't change the bound |
| **Bidirectional** BFS | ~O(b^(d/2)) | O(b^(d/2)) | two searches of half the depth (`b` = branching, `d` = distance) |

**Why O(V + E):** every vertex is enqueued and dequeued **exactly once** (the visited check prevents re-entry) → O(V); across all vertices, each edge is examined a constant number of times while scanning adjacency lists → O(E). Total **O(V + E)** with a list. A matrix forces an O(V) neighbor scan per vertex, giving **O(V²)** — the reason adjacency lists are preferred for sparse graphs (Topic 17).

**BFS vs DFS (Topic 19):**

| | **BFS** | **DFS (19)** |
|---|---|---|
| Structure | queue (FIFO) | stack / recursion (LIFO) |
| Order | level by level (breadth) | deep first (depth) |
| **Shortest path (unweighted)** | **✅ yes** | ❌ no (finds *a* path) |
| Space | O(width) — can be ~O(V) | O(height) — can be ~O(V) |
| Natural for | shortest path, levels, "nearest" | connectivity, cycles, **topological sort**, backtracking |
| Cheaper memory when | the graph is **deep/narrow** | the graph is **wide/shallow** |

---

## 6. Dry Runs

### 6.1 BFS traversal with distances (graph: 1-2, 1-3, 2-4, 3-4, 4-5)

```
start 1: dist{1:0} q=[1]
pop 1 → neighbors 2,3 new → dist{2:1,3:1} q=[2,3]
pop 2 → neighbor 4 new   → dist{4:2}       q=[3,4]
pop 3 → neighbor 4 seen
pop 4 → neighbor 5 new   → dist{5:3}       q=[5]
pop 5 → done
distances: {1:0, 2:1, 3:1, 4:2, 5:3}   (each = fewest edges from 1 ✓)
```

### 6.2 Level-by-level on the same graph

```
level 0: pop 1 → [1]            enqueue 2,3
level 1: pop 2,3 → [2,3]        enqueue 4 (from 2; 3 also sees 4 but it's visited)
level 2: pop 4 → [4]            enqueue 5
level 3: pop 5 → [5]
levels = [[1],[2,3],[4],[5]]  → max distance = 3 = (#levels − 1)
```

### 6.3 Multi-source BFS (01 Matrix), grid `[[0,0],[0,1]]`

```
seed zeros at dist 0: dist=[[0,0],[0,-1]] , q=[(0,0),(0,1),(1,0)]
pop (0,0): neighbors (0,1)done,(1,0)done
pop (0,1): neighbor (1,1) new → dist[1][1]=1 , q=[(1,0),(1,1)]
pop (1,0): neighbor (1,1) already set
pop (1,1): neighbors all set
dist = [[0,0],[0,1]]   (cell (1,1) is distance 1 from its nearest 0)
```

---

## 7. Patterns Recognition

### 7.1 The BFS signals

| Pattern | Trigger / clue | BFS form |
|---|---|---|
| **Shortest path / fewest steps (unweighted)** | "minimum number of steps/moves/edges", "shortest path" in an unweighted graph or grid | single-source BFS with distances |
| **Level-by-level** | "level order", "each level", "minimum depth", "zigzag", "right side view" | BFS snapshotting `len(queue)` |
| **Distance to nearest X (many sources)** | "nearest exit/gate/0", "rotting oranges", "time for all to ..." | **multi-source** BFS |
| **Fewest transformations between states** | "word ladder", "open the lock", "minimum genetic mutations", puzzle moves | BFS over an **implicit state-space** graph |
| **Minimum moves on a board** | "knight's shortest path", "jump game (min jumps)" | BFS on an implicit grid/graph |
| **Huge search space, both ends known** | "shortest transformation, large dictionary" | **bidirectional** BFS |

### 7.2 Keywords & hidden clues
- "**shortest / minimum number of steps / moves / edges**" in an **unweighted** setting → **BFS** (not DFS, not Dijkstra).
- "**level by level / each level / layer / minimum depth / zigzag / right view**" → BFS with layer snapshots.
- "**nearest / closest / distance to the nearest …**", "**rotting / spreading / flooding from multiple starts**" → **multi-source** BFS.
- "**transform A into B one change at a time / states / configurations / combinations**" → BFS on an implicit state graph.
- "**minimum mutations / word ladder / lock combination / knight moves**" → BFS.
- *Critical anti-signal:* edges have **different weights** → BFS is wrong; use **Dijkstra** (22) (or 0-1 BFS with a deque, Topic 09, if weights are 0/1).

### 7.3 The golden BFS rules
> **"Shortest / minimum steps" in an unweighted graph or grid → BFS** (a queue, marking visited on **enqueue**). **Per-level** work → snapshot `len(queue)`. **"Nearest of many"** → **multi-source** BFS (seed all sources at distance 0). And if edges have **weights**, switch to **Dijkstra** — BFS's shortest-path guarantee dies the moment edge costs differ.

---

## 8. Interview Mastery

### 8.1 Frequently asked questions
- **Binary Tree Level Order / Zigzag / Right Side View / Minimum Depth** — the level-snapshot family.
- **Shortest Path in Binary Matrix / Rotting Oranges / Walls and Gates / 01 Matrix** — grid BFS, often **multi-source**.
- **Word Ladder** — shortest transformation = BFS over an implicit state graph (and a bidirectional-BFS follow-up).
- **Open the Lock / Minimum Genetic Mutation / Snakes and Ladders** — state-space BFS.
- **Knight's shortest path / Jump Game IV** — BFS on an implicit graph.

### 8.2 Follow-up questions to anticipate
- "Why **BFS, not DFS**, for shortest path?" → BFS visits in **distance order**; DFS may reach a vertex via a longer path first.
- "What if edges are **weighted**?" → BFS fails; use **Dijkstra** (22) (or 0-1 BFS with a deque for 0/1 weights).
- "Find the **actual path**, not just its length." → track **parent** pointers and backtrack.
- "Distance from **many** sources?" → **multi-source** BFS (seed all at distance 0).
- "The search space is **huge**." → **bidirectional** BFS (meet in the middle), or A* with a heuristic.
- "Why mark visited on **enqueue**?" → to prevent the same vertex being enqueued multiple times.

### 8.3 Edge cases to handle proactively
- **Source == target** (distance 0).
- **Unreachable target / disconnected** graph (return −1 / None).
- **Single vertex**, **empty graph/grid**.
- **Cycles** — the `visited` set prevents infinite loops.
- **Multi-source with no sources** (immediately done) or **all cells are sources**.
- **Blocked cells / walls** on grids (skip them).

### 8.4 Traps & common mistakes

| Mistake | Fix |
|---|---|
| Marking visited on **dequeue** | mark on **enqueue** (else duplicates / wrong distances) |
| Using `list.pop(0)` as the queue | use `deque.popleft()` (O(1)) |
| BFS on a **weighted** graph for shortest path | use **Dijkstra** (22); BFS only works unweighted |
| Forgetting the `visited` set | infinite loop on cycles / redundant work |
| Not snapshotting `len(queue)` for levels | layers bleed together |
| Multi-source: enqueuing sources one at a time across iterations | seed **all** sources at distance 0 up front |
| Off-by-one in distance (counting nodes vs edges) | distance = parent's distance + 1 (edges) |
| Reconstructing path without parents | store `parent[neighbor] = node` to backtrack |

### 8.5 Phrases that score points
- "It's an **unweighted** shortest-path problem, so **BFS** gives the minimum number of steps — I mark visited on **enqueue**."
- "This needs per-level work, so I'll **snapshot `len(queue)`** to process one layer at a time."
- "Distance to the nearest source → **multi-source BFS**: seed every source at distance 0 and expand together."
- "If the edges had weights, BFS would be wrong — I'd switch to **Dijkstra**."

---

## 9. Variations

### 9.1 Single-source BFS
The standard form: shortest distances and a BFS tree from one source in O(V+E).

### 9.2 Multi-source BFS
Seed **all** sources at distance 0; each vertex gets the distance to its **nearest** source in one O(V+E) pass. The pattern for "rotting oranges," "01 Matrix," "walls and gates," "nearest exit."

### 9.3 Bidirectional BFS
Search from **both** the source and target, expanding the **smaller** frontier each step and stopping when they meet → reduces `O(b^d)` to `O(b^(d/2)})`. Great for huge but bounded search spaces (word ladder).

### 9.4 0-1 BFS (deque, Topic 09)
For edge weights in **{0, 1}**, a **deque** (push 0-edges to the front, 1-edges to the back) gives shortest paths in **O(V+E)** — a heap-free Dijkstra for that special case.

### 9.5 BFS on implicit graphs
**Grids/mazes**, **state spaces** (configurations + moves), and **board games** — generate neighbors on the fly rather than storing edges. This covers most BFS interview problems.

### 9.6 Level-order tree traversal (Topic 11)
BFS on a tree, processing nodes by depth — the special case behind level-order, zigzag, and minimum-depth tree problems.

### 9.7 Trade-offs at a glance

| Want | Choose |
|---|---|
| Shortest path, unweighted | BFS |
| Shortest path, weighted | Dijkstra (22) |
| Shortest path, 0/1 weights | 0-1 BFS (deque, 09) |
| Distance to nearest of many | multi-source BFS |
| Huge bounded search space | bidirectional BFS / A* |
| Connectivity / cycles / ordering | DFS (19) / union-find (21) |

---

## 10. Connections

```
BFS (Topic 18)  ── level-by-level traversal; queue-driven ──┐
   │                                                         │
   ├── runs on a Graph (17); ENGINE is a Queue (08, FIFO)    │
   │                                                         │
   ├── special case = Tree level-order (11)                  │
   │                                                         │
   ├── SHORTEST PATHS:                                       │
   │     unweighted          → BFS (this topic)              │
   │     0/1 weights         → 0-1 BFS (Deque, 09)           │
   │     general weights     → Dijkstra (22) / Bellman-Ford  │
   │                                                         │
   ├── vs DFS (19): breadth vs depth; shortest-path vs       │
   │                connectivity/cycles/backtracking         │
   │                                                         │
   └── Kahn's Topological Sort (20) is BFS-flavored (queue of in-degree 0)
```

**Mantra:** *Unweighted "shortest / minimum steps" → BFS (queue, mark on enqueue). Per-level → snapshot `len(queue)`. Nearest-of-many → multi-source. Weighted? Not BFS — that's Dijkstra.*

---

## 11. Mathematical Foundation

### 11.1 Why BFS finds shortest paths (the queue invariant)
**Invariant:** at all times the queue holds vertices in **non-decreasing order of distance** from the source, and the distances present span at most **two consecutive values** `d` and `d+1`. Proof by induction on dequeues: initially the queue holds only the source (distance 0). When a distance-`d` vertex is dequeued, its undiscovered neighbors are first-reachable at distance `d+1` and are appended to the back — after all distance-`d` vertices, preserving the ordering. Since vertices are therefore **dequeued in non-decreasing distance order** and each is marked the first time it's enqueued, the **first discovery of any vertex is at its minimum distance** → BFS computes shortest (fewest-edge) paths. ∎ A **stack** (LIFO) would instead expand the most recently discovered vertex, diving deep and potentially reaching a vertex via a longer path first — which is precisely why DFS does **not** give shortest paths.

### 11.2 Why BFS is O(V + E)
Each vertex is enqueued at most once (the visited mark blocks re-entry) and dequeued at most once → **O(V)** queue operations. When a vertex is dequeued, BFS scans its adjacency list once; summed over all vertices, this examines each edge a constant number of times (twice in an undirected adjacency list) → **O(E)**. Total **O(V + E)** with an adjacency list. (A matrix makes the neighbor scan O(V) per vertex → O(V²).)

### 11.3 The BFS tree and distance layers
The parent pointers BFS sets form a **BFS tree** rooted at the source, in which the **tree depth of a vertex equals its shortest distance** from the source. The vertices partition into **layers** `L₀ = {source}, L₁, L₂, …`, where `Lₖ` is exactly the set of vertices at distance `k`. Every non-tree edge connects vertices in the **same or adjacent** layers (for undirected graphs) — there are no edges that skip a layer, which is the structural reason BFS never "misses" a shorter route.

### 11.4 Multi-source BFS = single super-source
Seeding all sources at distance 0 is equivalent to adding a virtual **super-source** connected by zero-cost edges to every real source and running ordinary BFS from it: each vertex's BFS distance then equals its distance to the **nearest** real source. This justifies the multi-source pattern with the same shortest-path proof, still in **O(V+E)**.

---

## 12. Problem-Solving Framework

```
STEP 1 — IS IT SHORTEST-PATH / LEVELS / NEAREST (UNWEIGHTED)?
   "Minimum steps/moves/edges", "level by level", "nearest", "fewest
   transformations"? On an unweighted graph/grid/state space → BFS.
   (Weighted edges → Dijkstra (22), NOT BFS.)

STEP 2 — IDENTIFY THE GRAPH (often implicit)
   Explicit graph? Grid (cells + 4/8 neighbors)? State space (configs + moves)?
   Define how to generate a vertex's neighbors.

STEP 3 — CHOOSE THE BFS FLAVOR
   one start, shortest dist/path → single-source BFS (+ parent for the path)
   per-level work                → snapshot len(queue) each iteration
   nearest of many sources       → MULTI-SOURCE (seed all at distance 0)
   huge bounded space            → bidirectional BFS
   0/1 edge weights              → 0-1 BFS (deque, 09)

STEP 4 — IMPLEMENT THE TEMPLATE
   deque; mark visited on ENQUEUE; dequeue → process → enqueue undiscovered
   neighbors; track dist/parent as needed.

STEP 5 — HANDLE EDGES & VERIFY
   source==target, unreachable, disconnected, single node, walls, cycles.
   Confirm O(V+E) (or O(R·C) on a grid) and that the graph is truly unweighted.
```

---

## 13. Practice Problems

### Easy
1. **Binary Tree Level Order Traversal.** *Why here:* the canonical level-snapshot BFS. *Key insight:* process `len(queue)` nodes per layer.
2. **Find if Path Exists in Graph.** *Why here:* basic reachability via BFS. *Key insight:* BFS from source; reached target ⇒ path exists.
3. **Average of Levels in Binary Tree.** *Why here:* per-level aggregation. *Key insight:* sum each layer using the snapshot size.
4. **Flood Fill.** *Why here:* simplest grid BFS/DFS. *Key insight:* spread to same-color 4-neighbors from the start cell.

### Medium
5. **Rotting Oranges.** *Why here:* the flagship **multi-source** BFS. *Key insight:* seed all rotten cells at minute 0; the answer is the last layer's time.
6. **01 Matrix / Walls and Gates.** *Why here:* multi-source distance-to-nearest. *Key insight:* seed all 0s/gates; each cell's BFS distance = distance to the nearest.
7. **Shortest Path in Binary Matrix.** *Why here:* single-source grid BFS (8-directional). *Key insight:* BFS gives the fewest cells; track steps per layer.
8. **Word Ladder.** *Why here:* BFS over an **implicit state graph**. *Key insight:* neighbors = words one letter apart; BFS depth = shortest transformation length.
9. **Open the Lock / Minimum Genetic Mutation.** *Why here:* state-space BFS with a visited set. *Key insight:* each state is a vertex; one valid change = an edge; BFS finds the minimum moves.

### Hard
10. **Word Ladder II.** *Why here:* shortest paths **and** reconstruct *all* of them. *Key insight:* BFS to find layer distances, then DFS/backtrack along edges that strictly decrease distance.
11. **Shortest Path in a Grid with Obstacle Elimination / Bus Routes.** *Why here:* BFS over an **augmented state** (cell + remaining eliminations / routes taken). *Key insight:* the state includes extra dimensions; BFS still gives the minimum.
12. **Sliding Puzzle / Snakes and Ladders.** *Why here:* BFS over board configurations. *Key insight:* encode each configuration as a vertex; transitions are moves; BFS yields the fewest moves.

**Difficulty progression:** Easy = level-order and basic reachability/flood fill → Medium = multi-source grid BFS and implicit state-space search (word ladder, lock) → Hard = all-shortest-paths reconstruction and BFS over augmented/encoded state spaces.

---

## 14. Revision Notes

### ⏱️ 1-Minute Revision
- BFS = explore in **waves of increasing distance** using a **FIFO queue** (`deque`, `popleft`).
- In an **unweighted** graph it finds the **shortest path** (fewest edges) — the key property.
- **Mark visited on ENQUEUE** (not dequeue) to avoid duplicate entries.
- **Per-level** work → snapshot `len(queue)`; **nearest of many** → **multi-source** (seed all at distance 0).
- **Weighted edges → Dijkstra (22), not BFS**; 0/1 weights → 0-1 BFS (deque, 09).

### ⏳ 5-Minute Revision
- **Template:** `visited={start}`, `q=deque([start])`; pop → process → enqueue undiscovered neighbors (mark on enqueue).
- **Shortest-path proof:** queue stays in non-decreasing distance order (spans ≤ two layers) ⇒ first discovery = shortest distance; a **stack** wouldn't (that's DFS).
- **Costs:** O(V+E) list / O(V²) matrix / O(R·C) grid; space O(V).
- **Distances/paths:** `dist[nbr]=dist[node]+1`; reconstruct via `parent` backtracking.
- **Multi-source** = virtual super-source; seed all sources at distance 0; still O(V+E).
- **Variations:** multi-source, **bidirectional** (O(b^(d/2))), 0-1 BFS, implicit grid/state-space, tree level-order.
- **vs DFS:** breadth vs depth; **BFS = shortest path (unweighted)**, DFS = connectivity/cycles/topo/backtracking; choose by memory (deep→BFS, wide→DFS).
- **Traps:** mark on dequeue; `pop(0)`; BFS on weighted graphs; missing visited; no layer snapshot; seeding sources late.

### 🎯 Interview Cheat Sheet

| Situation | Say / Do |
|---|---|
| "Min steps / shortest path" (unweighted) | **BFS** (`deque`, mark on enqueue). |
| Level order / per level / min depth | BFS, **snapshot `len(queue)`** per layer. |
| Nearest of many sources / rotting / 01 matrix | **multi-source** BFS (seed all at dist 0). |
| Fewest transformations / word ladder / lock | BFS over an **implicit state graph**. |
| Need the actual path | track **parent** pointers, backtrack. |
| Huge bounded search space | **bidirectional** BFS / A*. |
| Edges have weights | **Dijkstra** (22), not BFS. |
| 0/1 edge weights | **0-1 BFS** (deque, 09). |
| Grid problem | treat as implicit graph; 4/8 `DIRS`. |
| Avoid duplicates | mark visited **on enqueue**. |

**Golden rules:**
1. BFS explores **level by level** with a **FIFO queue** → **shortest path in unweighted graphs**.
2. **Mark visited on enqueue** so each vertex enters the queue once.
3. **Per-level** → snapshot `len(queue)`; **nearest-of-many** → multi-source (all sources at distance 0).
4. BFS is **O(V+E)** with an adjacency list (O(R·C) on a grid).
5. **Weighted edges break BFS** — use Dijkstra (22); for 0/1 weights use 0-1 BFS (deque).

---

*End of Topic 18 — Breadth-First Search. Type `CONTINUE` for Topic 19 — Depth-First Search (DFS): recursive and iterative, the discovery/finish-time framework, edge classification, and its role in connectivity, cycle detection, and topological sort.*
