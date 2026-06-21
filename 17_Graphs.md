# 📚 The Complete DSA Handbook — Python-First

> A single, synthesized knowledge base for **interview preparation**, **competitive programming**, and **long-term mastery**. Python-first, beginner → advanced. Each file = one topic, same 14-section structure throughout.

**Roadmap progress**

| # | Topic | Status |
|---|-------|--------|
| 01–05 | Big-O · Recursion · Arrays · Strings · Hashing | ✅ done |
| 06–09 | Linked Lists · Stacks · Queues · Deques | ✅ done |
| 10–13 | Heaps · Trees · BST · Balanced Trees | ✅ done |
| 14–16 | Tries · Segment Trees · Fenwick Trees | ✅ done |
| **17** | **Graphs** | ✅ **this file** |
| 18 | Breadth-First Search (BFS) | ⬜ next (type `CONTINUE`) |
| 19–37 | … (DFS → Mathematical Algorithms) | ⬜ |

---

# Topic 17 — Graphs

> The most **general** data structure: vertices connected by edges, modeling *any* pairwise relationship — social networks, road maps, the web, dependencies, state spaces. Trees (Topic 11) and linked lists (Topic 06) are just special cases. This topic is the **launchpad**: the vocabulary (directed/weighted/cyclic, components, DAG) and the two representations (**adjacency list** vs **matrix**) that every later graph algorithm — **BFS (18), DFS (19), topological sort (20), union-find (21), shortest paths (22), MST (23), advanced (34)** — is built on.

---

## 1. What Is It?

### Formal definition
A **graph** `G = (V, E)` is a set of **vertices** (nodes) `V` together with a set of **edges** `E`, where each edge connects a pair of vertices. Edges may be **directed** (one-way, `u → v`) or **undirected** (symmetric, `u — v`), and may carry **weights** (costs). A graph captures **pairwise relationships** among entities — the most general of the structures in this handbook.

### Intuition
**Dots and lines:** the dots are entities (people, cities, web pages, tasks), the lines are relationships (friendships, roads, hyperlinks, dependencies). Unlike a tree, a graph has **no root**, **no hierarchy**, and **may contain cycles** — connections can go anywhere. Everything graph algorithms do is *explore* or *measure* this web of connections.

### Real-world analogy
- **Social network:** people = vertices, friendships = (undirected) edges; "follows" = directed edges.
- **Road map / flight routes:** intersections/airports = vertices, roads/flights = (weighted) edges.
- **The web:** pages = vertices, hyperlinks = directed edges.
- **Build/dependency system:** tasks = vertices, "must precede" = directed edges (a DAG).

### Why it exists
1. **Relationships are everywhere** — any "X relates to Y" data is a graph; nothing else models arbitrary connectivity.
2. **It's the foundation for a whole algorithm family** — traversal (BFS/DFS), shortest paths, connectivity, cycle detection, ordering, spanning trees, flow — all operate on graphs.
3. **It generalizes trees and lists** — a tree is a connected acyclic graph; a linked list is a path graph; mastering graphs subsumes both.
4. **Implicit graphs are pervasive** — grids, mazes, board states, and word ladders are graphs in disguise, so graph techniques apply far beyond explicit "network" problems.

---

## 2. Core Theory

### 2.1 Vocabulary (used precisely in every later topic)

| Term | Meaning |
|---|---|
| **Vertex / node** | an entity; `\|V\|` = number of vertices |
| **Edge** | a connection between two vertices; `\|E\|` = number of edges |
| **Adjacent / neighbor** | two vertices joined by an edge |
| **Degree** | number of incident edges; directed → **in-degree** + **out-degree** |
| **Path** | a sequence of vertices connected by edges |
| **Cycle** | a path that returns to its start |
| **Connected** | (undirected) every vertex reachable from every other |
| **Component** | a maximal connected subgraph |
| **Strongly connected** | (directed) every vertex reaches every other (Topic 34) |

### 2.2 Types of graphs (classify before choosing an algorithm)

| Dimension | Options | Why it matters |
|---|---|---|
| **Direction** | **directed** (`u→v`) vs **undirected** (`u—v`) | undirected `add_edge` adds *both* directions |
| **Weights** | **weighted** vs **unweighted** | unweighted shortest path → BFS; weighted → Dijkstra/Bellman-Ford (22) |
| **Cycles** | **cyclic** vs **acyclic** | a directed acyclic graph (**DAG**) has a topological order (20) |
| **Connectivity** | **connected** vs **disconnected** | must loop over all vertices to cover every component |
| **Density** | **dense** (`E ≈ V²`) vs **sparse** (`E ≈ V`) | decides list vs matrix representation |
| **Simplicity** | **simple** vs **multigraph / self-loops** | affects edge-count bounds and dedup |

A **DAG** (Directed Acyclic Graph) is special enough to name: it models **dependencies/scheduling** and is the domain of topological sort (Topic 20).

### 2.3 Representation #1 — adjacency list (the default)
For each vertex, store a **list of its neighbors** (a `dict`/array of lists). **Space O(V + E)**; iterating a vertex's neighbors is **O(degree)**; checking whether a specific edge exists is **O(degree)**. This is the **default for sparse graphs** (which is most real graphs) and what nearly every traversal algorithm uses.

### 2.4 Representation #2 — adjacency matrix
A **V×V grid** where `M[u][v]` is 1 (or the weight) if an edge exists, else 0 (or ∞). **Space O(V²)**; an **edge-existence check is O(1)**; iterating a vertex's neighbors is **O(V)** (scan a row). Best for **dense graphs** or when you need **fast edge lookups**. Symmetric for undirected graphs.

### 2.5 Representation #3 — edge list
Just a list of edges `(u, v)` or `(u, v, w)`. **Space O(E)**. Used by algorithms that process edges as a batch: **Kruskal's MST** (sort all edges, Topic 23) and **Bellman-Ford** (relax all edges, Topic 22).

### 2.6 The representation trade-off, and implicit graphs
**The core decision:** sparse graph or neighbor-iteration-heavy → **adjacency list** (O(V+E) space); dense graph or edge-query-heavy → **adjacency matrix** (O(V²) space, O(1) checks). **Grids are implicit graphs** — each cell is a vertex with edges to its 4 (or 8) neighbors; you **traverse the grid directly** instead of building a graph, a hugely common interview setup (islands, mazes, flood fill).

---

## 3. Visual Understanding

### 3.1 Undirected vs directed
```
UNDIRECTED                         DIRECTED
   A —— B                            A ──▶ B
   │   ╱│                            │     ▲
   │  ╱ │                            ▼     │
   C ╱  D                            C ──▶ D
edges {A-B, A-C, B-C, B-D}          edges {A→B, A→C, C→D, D→B}
neighbors(A) = {B, C}               out(A) = {B, C} ; in(A) = {}
```

### 3.2 One graph, three representations
```
Undirected graph: vertices 0,1,2,3 ; edges (0-1), (0-2), (1-2), (2-3)

ADJACENCY LIST            ADJACENCY MATRIX           EDGE LIST
0: [1, 2]                     0  1  2  3             [(0,1),
1: [0, 2]                  0 [ 0  1  1  0 ]           (0,2),
2: [0, 1, 3]               1 [ 1  0  1  0 ]           (1,2),
3: [2]                     2 [ 1  1  0  1 ]           (2,3)]
                           3 [ 0  0  1  0 ]
O(V+E) space              O(V²) space                O(E) space
O(deg) neighbor scan      O(1) edge check            edge-centric (Kruskal, B-F)
best: SPARSE              best: DENSE
```

### 3.3 Degree, path, cycle, components
```
component 1:  1 —— 2 —— 4        component 2:  5 —— 6
              │    │
              └─ 3 ┘
degree(2) = 3 (neighbors 1, 3, 4)     path: 1→2→4
cycle: 1 → 2 → 3 → 1                   two components → not connected
handshake: Σ deg = 2·|E|
```

### 3.4 A DAG (dependencies → an order exists)
```
DAG — "must come before":
   underwear ─▶ pants ─▶ shoes
   socks ─────────────▶ shoes
   shirt ─▶ tie ─▶ jacket
no cycle ⇒ a valid "do A before B" ordering exists  →  topological sort (Topic 20)
```

---

## 4. Python Implementation

### 4.1 Beginner — build the three representations

```python
from collections import defaultdict

def build_adjacency_list(n, edges, directed=False):
    """Default representation. O(V + E) space."""
    g = defaultdict(list)
    for u, v in edges:
        g[u].append(v)
        if not directed:
            g[v].append(u)            # undirected → add BOTH directions
    return g

def build_adjacency_matrix(n, edges, directed=False):
    """O(V²) space; O(1) edge checks."""
    m = [[0] * n for _ in range(n)]
    for u, v in edges:
        m[u][v] = 1
        if not directed:
            m[v][u] = 1
    return m

def build_weighted_list(n, edges, directed=False):
    """Adjacency list of (neighbor, weight) pairs."""
    g = defaultdict(list)
    for u, v, w in edges:
        g[u].append((v, w))
        if not directed:
            g[v].append((u, w))
    return g
```

### 4.2 Interview — a reusable Graph class

```python
class Graph:
    def __init__(self, directed=False, weighted=False):
        self.adj = defaultdict(list)
        self.directed = directed
        self.weighted = weighted
        self.V = set()

    def add_edge(self, u, v, w=1):
        self.V.add(u); self.V.add(v)
        self.adj[u].append((v, w) if self.weighted else v)
        if not self.directed:                       # mirror for undirected graphs
            self.adj[v].append((u, w) if self.weighted else u)

    def neighbors(self, u):
        return self.adj[u]                          # O(deg(u))

    def has_edge(self, u, v):                        # O(deg(u)) with a list
        targets = (n for n, _ in self.adj[u]) if self.weighted else self.adj[u]
        return v in targets

    def vertices(self):
        return self.V

    def degree(self, u):
        return len(self.adj[u])
```

### 4.3 Optimized — grids as implicit graphs (a top interview pattern)

```python
# A grid IS a graph: each cell (r, c) is a vertex; edges go to its 4 (or 8) neighbors.
# DON'T build an explicit graph — iterate neighbors on the fly.
DIRS4 = ((1, 0), (-1, 0), (0, 1), (0, -1))
DIRS8 = DIRS4 + ((1, 1), (1, -1), (-1, 1), (-1, -1))

def neighbors_in_grid(grid, r, c, dirs=DIRS4):
    rows, cols = len(grid), len(grid[0])
    for dr, dc in dirs:
        nr, nc = r + dr, c + dc
        if 0 <= nr < rows and 0 <= nc < cols:        # stay in bounds
            yield nr, nc

# Count connected components of '1's (Number of Islands) — DFS on the implicit grid graph:
def num_islands(grid):
    if not grid: return 0
    rows, cols = len(grid), len(grid[0])
    seen = set()
    def dfs(r, c):
        stack = [(r, c)]
        while stack:
            cr, cc = stack.pop()
            for nr, nc in neighbors_in_grid(grid, cr, cc):
                if grid[nr][nc] == '1' and (nr, nc) not in seen:
                    seen.add((nr, nc)); stack.append((nr, nc))
    count = 0
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == '1' and (r, c) not in seen:
                seen.add((r, c)); dfs(r, c); count += 1   # each new start = 1 component
    return count
```

### 4.4 Python tricks & gotchas

| Pattern / pitfall | Note |
|---|---|
| `defaultdict(list)` | the idiomatic adjacency list — no `KeyError` on new vertices |
| **directed vs undirected** ⚠️ | undirected `add_edge` must add **both** `u→v` and `v→u` |
| **matrix for large sparse graphs** ⚠️ | O(V²) memory blows up; use a list when `E ≪ V²` |
| grids = implicit graphs | iterate neighbors with a `DIRS` tuple; don't materialize a graph |
| `set` for `visited` | O(1) membership; essential for traversal correctness |
| tuple `(r, c)` keys | grid cells are hashable coordinates |
| **isolated / disconnected vertices** ⚠️ | loop over *all* vertices to cover every component |
| weighted edges as `(neighbor, weight)` | keep a consistent tuple shape across the graph |
| reading input | parse edges into `defaultdict(list)`; 0- vs 1-indexed vertices is a common off-by-one |

---

## 5. Complexity Analysis

| Aspect | Adjacency List | Adjacency Matrix | Edge List |
|---|---|---|---|
| Space | **O(V + E)** | **O(V²)** | **O(E)** |
| Add an edge | O(1) | O(1) | O(1) |
| Edge exists `(u, v)`? | O(deg(u)) | **O(1)** | O(E) |
| Iterate neighbors of `u` | **O(deg(u))** | O(V) | O(E) |
| Iterate all edges | O(V + E) | O(V²) | **O(E)** |
| Best for | **sparse graphs** (most) | **dense graphs / fast edge checks** | edge-centric algorithms |

**Why these numbers:** an adjacency **list** stores exactly the edges that exist, so space is O(V+E) and you can walk a vertex's neighbors in O(degree) — but answering "is there an edge `u→v`?" means scanning that list (O(degree)). A **matrix** reserves a slot for *every* possible pair, so space is O(V²) and edge checks are O(1), but you waste space on absences and must scan a whole row (O(V)) to find real neighbors. **Most graphs are sparse** (`E = O(V)`), so the **adjacency list is the default**; switch to a matrix only when the graph is **dense** or you do many edge-existence queries. (Nearly all later algorithms quote O(V+E), which assumes an adjacency list.)

---

## 6. Dry Runs

### 6.1 Build an adjacency list from edges (undirected)

```
n = 4, edges = [(0,1), (0,2), (1,2), (2,3)], directed = False
(0,1): g[0]+= 1, g[1]+= 0     → 0:[1]   1:[0]
(0,2): g[0]+= 2, g[2]+= 0     → 0:[1,2] 2:[0]
(1,2): g[1]+= 2, g[2]+= 1     → 1:[0,2] 2:[0,1]
(2,3): g[2]+= 3, g[3]+= 2     → 2:[0,1,3] 3:[2]
final: {0:[1,2], 1:[0,2], 2:[0,1,3], 3:[2]}   (Σ list lengths = 2·|E| = 8)
```

### 6.2 The same graph as a matrix

```
start 4×4 zeros; for each edge set M[u][v]=M[v][u]=1:
      0 1 2 3
   0 [0 1 1 0]
   1 [1 0 1 0]
   2 [1 1 0 1]
   3 [0 0 1 0]
edge (1,3)? M[1][3] = 0 → no edge   (O(1) check)
neighbors(2)? scan row 2 → columns 0,1,3 are 1 → {0,1,3}   (O(V) scan)
```

### 6.3 Sparse vs dense — why the choice matters

```
SPARSE: V = 10⁶, E = 2·10⁶ (a road network)
  adjacency list ≈ 3·10⁶ entries  ✓ fits easily
  adjacency matrix = (10⁶)² = 10¹² cells  ✗ impossible (terabytes)

DENSE: V = 1000, E ≈ 500,000 (near-complete)
  matrix = 10⁶ cells, O(1) edge checks — perfectly fine and convenient
```

---

## 7. Patterns Recognition

### 7.1 Recognizing a graph problem (and which kind)

| Signal | It's a graph because… | Then pick |
|---|---|---|
| "**network / connections / friends / followers**" | entities + relationships | adjacency list |
| "**grid / maze / board / matrix of cells**" | cells = vertices, neighbors = edges | implicit grid graph |
| "**dependencies / prerequisites / build order**" | "must precede" = directed edges (DAG) | topological sort (20) |
| "**shortest path / minimum steps / cheapest route**" | path optimization | BFS (unweighted, 18) / Dijkstra (weighted, 22) |
| "**groups / connected / are X and Y linked?**" | connectivity | DFS/BFS components or union-find (21) |
| "**state transitions / word ladder / puzzle moves**" | states = vertices, moves = edges | implicit state-space graph + BFS |
| "**spanning / connect all at min cost**" | minimum connecting subgraph | MST (23) |

### 7.2 Keywords & hidden clues
- "**network, graph, nodes, edges, vertices, connections, relationships**" → explicit graph.
- "**grid, matrix, maze, island, region, flood fill, rotting**" → **implicit grid graph** (don't build it; traverse cells).
- "**prerequisite, dependency, build/compile order, course schedule**" → directed graph / **DAG** → topological sort (20).
- "**shortest / fewest steps / minimum moves**" (unweighted) → **BFS** (18); with weights → **Dijkstra/Bellman-Ford** (22).
- "**connected, component, friend circles, provinces, are they linked**" → DFS/BFS or **union-find** (21).
- "**transform A into B one step at a time / states / configurations**" → state-space graph + BFS.
- *Representation cue:* sparse / "neighbors" → **adjacency list**; dense / "is there an edge between" → **matrix**.

### 7.3 The golden graph rules
> **First classify the graph** — directed? weighted? cyclic? — because that dictates the algorithm. **Default to an adjacency list** (sparse); use a matrix only for dense graphs or O(1) edge checks. **Grids and state spaces are graphs in disguise** — traverse them directly. And remember the launchpad map: **unweighted shortest path → BFS (18); ordering a DAG → topo sort (20); connectivity → DFS/union-find (19/21); weighted paths → 22; spanning → MST (23)**.

---

## 8. Interview Mastery

### 8.1 Frequently asked questions (foundational/representation)
- **Build / represent a graph** from an edge list (adjacency list vs matrix).
- **Clone Graph** — deep-copy with a visited map (vertices → clones).
- **Number of Islands / Provinces / Connected Components** — components on an (implicit or explicit) graph.
- **Find if Path Exists / Find the Town Judge** — basic connectivity & degree reasoning.
- *Setup question:* "How would you represent this graph, and why?"

### 8.2 Follow-up questions to anticipate
- "**Which representation** and why?" → list for sparse / neighbor iteration; matrix for dense / O(1) edge checks.
- "**Directed or undirected**, weighted or not, cyclic?" → drives algorithm choice and `add_edge`.
- "Is the graph **connected**? handle multiple **components**?" → loop over all vertices.
- "Could it have **self-loops / multi-edges**?" → dedup or allow per the problem.
- "The input is a **grid** — build a graph?" → no, traverse the grid directly.
- "What's the **space** of a matrix here?" → O(V²) — too big for large sparse graphs.

### 8.3 Edge cases to handle proactively
- **Empty graph** / **single vertex** / **no edges**.
- **Disconnected** graph (multiple components) — don't assume one traversal covers everything.
- **Self-loops** (`u→u`) and **parallel/multi-edges**.
- **Directed vs undirected** mismatch in `add_edge` (the classic bug).
- **0-indexed vs 1-indexed** vertices in the input.
- **Isolated vertices** that appear in `V` but in no edge.

### 8.4 Traps & common mistakes

| Mistake | Fix |
|---|---|
| Undirected graph, adding only one direction | add **both** `u→v` and `v→u` |
| Adjacency matrix for a huge sparse graph | use an **adjacency list** (O(V+E)) |
| Assuming the graph is connected | iterate **all** vertices to cover every component |
| Building an explicit graph for a grid | treat the **grid as an implicit graph** |
| Forgetting `visited` (infinite loop on cycles) | maintain a `set`/array of visited vertices |
| Off-by-one with 1-indexed vertices | normalize indices when parsing input |
| Ignoring weights when they matter | unweighted → BFS; weighted → Dijkstra/Bellman-Ford |
| Mixing tuple shapes (weighted vs not) | keep neighbor entries consistent |

### 8.5 Phrases that score points
- "First I'll **classify** the graph — it's directed, unweighted, possibly cyclic — which tells me to use BFS for shortest path."
- "It's **sparse**, so an **adjacency list** is O(V+E); a matrix would waste O(V²)."
- "This grid is an **implicit graph** — each cell connects to its four neighbors, so I'll traverse it directly."
- "I'll loop over **all** vertices to handle a **disconnected** graph and count components."

---

## 9. Variations

### 9.1 By direction / weight / cycles
**Directed vs undirected**, **weighted vs unweighted**, **cyclic vs acyclic** — the three axes that determine which algorithm applies. A **DAG** (directed acyclic) is the special case enabling topological sort (20) and DAG shortest paths.

### 9.2 Special structures
- **Tree:** connected, acyclic, undirected, exactly `V−1` edges (Topic 11).
- **Bipartite:** vertices 2-colorable with no same-color edge (detect via BFS/DFS coloring, Topic 18) — models matching problems.
- **Complete graph:** every pair connected (`E = V(V−1)/2` undirected).
- **DAG:** dependencies/scheduling.
- **Multigraph / with self-loops:** parallel edges or `u→u` allowed.

### 9.3 Implicit graphs (no explicit `E`)
**Grids/mazes** (cells + adjacency), **state spaces** (configurations + moves: word ladder, 8-puzzle, lock combinations), and **game trees**. You generate neighbors **on the fly** rather than storing edges — the most common interview disguise.

### 9.4 Representations (recap)
**Adjacency list** (sparse default), **adjacency matrix** (dense / O(1) edge checks), **edge list** (Kruskal/Bellman-Ford). Hybrid/compressed forms (e.g., CSR) exist for very large static graphs.

### 9.5 Trade-offs at a glance

| Want | Choose |
|---|---|
| Sparse graph, iterate neighbors | adjacency list |
| Dense graph, O(1) edge checks | adjacency matrix |
| Edge-batch algorithms (Kruskal, Bellman-Ford) | edge list |
| Grid / maze / state space | implicit graph (traverse directly) |
| Dependencies / ordering | DAG + topological sort (20) |
| Connectivity / grouping | DFS-BFS components or union-find (21) |

---

## 10. Connections

```
GRAPHS (Topic 17)  ── vertices + edges; the most general structure ──┐
   │                                                                  │
   ├── GENERALIZES Trees (11, connected acyclic) & Linked Lists (06, a path)
   │                                                                  │
   ├── REPRESENTATIONS: adjacency list (↔ Linked Lists 06 / Hashing 05),
   │                    adjacency matrix (↔ 2D Arrays 03), edge list
   │                                                                  │
   └── LAUNCHPAD for the graph-algorithm family:
         BFS (18)            — unweighted shortest paths, level order
         DFS (19)            — connectivity, cycles, components, backtracking
         Topological Sort(20)— ordering a DAG (Kahn's queue / DFS)
         Union-Find (21)     — dynamic connectivity, Kruskal
         Shortest Paths (22) — Dijkstra (heap), Bellman-Ford (edge list)
         MST (23)            — Kruskal (edge list+DSU) / Prim (heap)
         Advanced Graph (34) — SCC, bridges, articulation, max-flow, etc.
```

**Mantra:** *Classify first (directed? weighted? cyclic?), then choose: adjacency list for sparse, matrix for dense, edge list for edge-batch algorithms. Grids and state spaces are graphs in disguise — traverse them directly. Everything from BFS to MST builds on this.*

---

## 11. Mathematical Foundation

### 11.1 Edge-count bounds
For a **simple undirected** graph on `V` vertices, the number of edges satisfies `0 ≤ |E| ≤ C(V, 2) = V(V−1)/2` (every distinct pair at most once). For a **simple directed** graph, up to `V(V−1)` (ordered pairs, no self-loops) — or `V²` if self-loops are allowed. These bounds define **dense** (`|E| = Θ(V²)`) versus **sparse** (`|E| = O(V)`), the property that decides list-vs-matrix and shows up in every complexity bound.

### 11.2 The handshake lemma
In any undirected graph, **`Σ_v deg(v) = 2·|E|`** — summing degrees counts each edge twice (once at each endpoint). A corollary: **the number of odd-degree vertices is even**. This underlies Eulerian-path conditions (a connected graph has an Euler circuit iff every vertex has even degree) and many counting arguments.

### 11.3 Tree characterizations (graph ⇄ tree)
For a graph on `V` vertices, **any two of these three imply the third** (and all three define a *tree*): (1) **connected**, (2) **acyclic**, (3) has exactly **`V−1` edges**. Adding any edge to a tree creates exactly one cycle; removing any edge disconnects it. This is the precise bridge to Topic 11 and the basis for spanning trees (Topic 23).

### 11.4 Components and reachability
An undirected graph partitions into **connected components** (maximal sets of mutually reachable vertices). A directed graph partitions into **strongly connected components** (Topic 34). A traversal (BFS/DFS) started at one vertex visits exactly its component, so to process the **whole** graph you must restart from every yet-unvisited vertex — the reason component-counting loops over all `V`.

### 11.5 Why algorithm bounds are O(V + E)
Most graph traversals visit **each vertex once** and examine **each edge a constant number of times** (twice in an undirected adjacency list). With an adjacency list, the total work is therefore proportional to `V + E` → **O(V + E)** — the canonical graph-algorithm complexity. With an adjacency matrix, scanning neighbors costs O(V) per vertex, pushing the same traversals to **O(V²)** — which is *why* the adjacency list is preferred for sparse graphs.

---

## 12. Problem-Solving Framework

```
STEP 1 — IS IT A GRAPH? (often disguised)
   Entities + relationships? A grid/maze/board? Dependencies? State transitions?
   "Connected / shortest path / order / groups"? → model it as a graph.

STEP 2 — CLASSIFY THE GRAPH
   Directed or undirected? Weighted or unweighted? Cyclic or a DAG?
   Connected or possibly several components? Dense or sparse?
   (These four answers determine the algorithm.)

STEP 3 — CHOOSE THE REPRESENTATION
   sparse / iterate neighbors      → adjacency list (defaultdict(list))  [default]
   dense / many edge-existence Qs  → adjacency matrix
   edge-batch (Kruskal/Bellman-Ford)→ edge list
   grid / state space              → implicit graph (generate neighbors on the fly)

STEP 4 — MAP TO THE RIGHT ALGORITHM
   unweighted shortest path / levels → BFS (18)
   reachability / cycles / components→ DFS (19) or union-find (21)
   order a DAG                       → topological sort (20)
   weighted shortest path            → Dijkstra / Bellman-Ford (22)
   connect-all-at-min-cost           → MST (23)

STEP 5 — IMPLEMENT WITH CARE & VERIFY
   undirected → add both directions; keep a visited set; loop over ALL vertices
   for disconnected graphs; mind 0/1-indexing, self-loops, multi-edges.
   Confirm O(V + E) with a list (vs O(V²) with a matrix).
```

---

## 13. Practice Problems

### Easy
1. **Find if Path Exists in Graph.** *Why here:* basic build + reachability. *Key insight:* adjacency list + a BFS/DFS/union-find from source to target.
2. **Number of Islands.** *Why here:* the canonical **implicit grid graph** + component count. *Key insight:* each unvisited land cell starts a new component; flood-fill its neighbors.
3. **Find the Town Judge.** *Why here:* in-/out-degree reasoning on a directed graph. *Key insight:* the judge has in-degree `n−1` and out-degree 0.
4. **Find Center of Star Graph.** *Why here:* degree intuition. *Key insight:* the center appears in every edge (degree `n−1`).

### Medium
5. **Clone Graph.** *Why here:* traversal + a vertex→clone map. *Key insight:* DFS/BFS while memoizing clones to handle cycles and shared neighbors.
6. **Number of Provinces / Connected Components in an Undirected Graph.** *Why here:* component counting on an explicit graph. *Key insight:* DFS/BFS from each unvisited vertex, or union-find (21).
7. **Course Schedule.** *Why here:* a DAG / cycle-detection setup (full solution in Topic 20). *Key insight:* prerequisites are directed edges; a feasible schedule exists iff the graph is acyclic.
8. **Rotting Oranges / Walls and Gates.** *Why here:* **multi-source BFS** on a grid (engine = queue, Topic 18). *Key insight:* the grid is an implicit graph; seed all sources and expand in waves.

### Hard
9. **Word Ladder.** *Why here:* an **implicit state-space graph** (words = vertices, one-letter changes = edges). *Key insight:* BFS over generated neighbors gives the shortest transformation; don't materialize all edges.
10. **Reconstruct Itinerary.** *Why here:* an **Eulerian path** on a directed multigraph (Hierholzer's algorithm). *Key insight:* use degrees and a stack to build a trail using every edge once.
11. **Graph Valid Tree.** *Why here:* the tree characterization in code. *Key insight:* it's a tree iff it's connected **and** has exactly `V−1` edges (no cycle).
12. **Is Graph Bipartite? / Possible Bipartition.** *Why here:* 2-coloring via traversal. *Key insight:* BFS/DFS color vertices alternately; a same-color edge means not bipartite.

**Difficulty progression:** Easy = building a graph and basic reachability/degree/grid-component reasoning → Medium = cloning with memoization, component counting, and grid multi-source BFS → Hard = implicit state-space BFS, Eulerian paths, the tree characterization, and bipartite checking — all of which set up the dedicated algorithm topics (18–23, 34).

---

## 14. Revision Notes

### ⏱️ 1-Minute Revision
- Graph `G = (V, E)` = vertices + edges; the most general structure (trees/lists are special cases).
- **Classify first:** directed/undirected · weighted/unweighted · cyclic/acyclic (DAG) · connected? · dense/sparse.
- **Adjacency list** (O(V+E), default for sparse) vs **adjacency matrix** (O(V²), O(1) edge check, dense) vs **edge list** (O(E), for Kruskal/Bellman-Ford).
- **Grids & state spaces are implicit graphs** — traverse directly; keep a `visited` set; loop all vertices for components.
- **Launchpad:** BFS (18) · DFS (19) · topo sort (20) · union-find (21) · shortest paths (22) · MST (23) · advanced (34).

### ⏳ 5-Minute Revision
- **Vocab:** vertex, edge, degree (in/out), path, cycle, connected, component, strongly connected, DAG.
- **Representations & costs:** list — space O(V+E), neighbor scan O(deg), edge check O(deg); matrix — space O(V²), neighbor scan O(V), edge check O(1); edge list — O(E), edge-centric algos.
- **Choose:** sparse/neighbor-heavy → list; dense/edge-query-heavy → matrix; edge-batch → edge list; grid/state space → implicit.
- **Undirected `add_edge` adds both directions;** use a `set` for visited; restart traversal per unvisited vertex (disconnected graphs).
- **Math:** undirected `0 ≤ E ≤ V(V−1)/2`; **handshake `Σdeg = 2E`** (even # of odd-degree vertices); **tree** = connected + acyclic + `V−1` edges (any two imply the third); traversals are **O(V+E)** with a list, O(V²) with a matrix.
- **Map to algorithms:** unweighted shortest path → BFS; reachability/cycles/components → DFS/union-find; DAG order → topo sort; weighted paths → Dijkstra/Bellman-Ford; connect-all → MST.
- **Traps:** one-directional undirected edges; matrix on huge sparse graphs; assuming connected; building a graph for a grid; missing `visited`; 0/1-indexing.

### 🎯 Interview Cheat Sheet

| Situation | Say / Do |
|---|---|
| First step on any graph problem | **classify**: directed? weighted? cyclic? connected? dense? |
| Sparse graph / iterate neighbors | **adjacency list** (`defaultdict(list)`), O(V+E). |
| Dense / many "is there an edge?" | **adjacency matrix**, O(1) checks. |
| Kruskal / Bellman-Ford | **edge list**. |
| Grid / maze / islands | **implicit graph** — traverse cells, don't build edges. |
| Undirected edge | add **both** `u→v` and `v→u`. |
| Disconnected graph / count components | loop over **all** vertices; restart traversal. |
| Unweighted shortest path | **BFS** (18); weighted → Dijkstra/Bellman-Ford (22). |
| Dependencies / ordering | **DAG** → topological sort (20). |
| Tree check | connected **and** exactly `V−1` edges. |

**Golden rules:**
1. A graph is **vertices + edges** — model relationships, grids, and state spaces as graphs.
2. **Classify before solving** (directed/weighted/cyclic/connected/dense) — it picks the algorithm.
3. **Adjacency list (sparse, O(V+E)) is the default;** matrix for dense / O(1) edge checks; edge list for edge-batch algorithms.
4. **Grids/state spaces are implicit graphs** — traverse directly with a `visited` set and a neighbor generator.
5. Traversals are **O(V+E)** with a list; remember the launchpad — **BFS, DFS, topo sort, union-find, shortest paths, MST**.

---

*End of Topic 17 — Graphs. Type `CONTINUE` for Topic 18 — Breadth-First Search (BFS): the queue-driven level-by-level traversal, why it yields shortest paths in unweighted graphs, multi-source BFS, and grid/state-space applications.*
