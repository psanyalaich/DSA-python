# 📚 The Complete DSA Handbook — Python-First

> A single, synthesized knowledge base for **interview preparation**, **competitive programming**, and **long-term mastery**. Python-first, beginner → advanced. Each file = one topic, same 14-section structure throughout.

**Roadmap progress**

| # | Topic | Status |
|---|-------|--------|
| 01–05 | Big-O · Recursion · Arrays · Strings · Hashing | ✅ done |
| 06–09 | Linked Lists · Stacks · Queues · Deques | ✅ done |
| 10–13 | Heaps · Trees · BST · Balanced Trees | ✅ done |
| 14–16 | Tries · Segment Trees · Fenwick Trees | ✅ done |
| 17–22 | Graphs · BFS · DFS · Topo Sort · Union-Find · Shortest Paths | ✅ done |
| **23** | **Minimum Spanning Trees** | ✅ **this file** |
| 24 | Dynamic Programming | ⬜ next (type `CONTINUE`) |
| 25–37 | … (Greedy → Mathematical Algorithms) | ⬜ |

---

# Topic 23 — Minimum Spanning Trees (MST)

> The **cheapest way to connect everything**. Given a connected, undirected, weighted graph, an MST is the subset of edges that links all vertices with **minimum total weight** and **no cycles** (a spanning tree: exactly `V−1` edges). Two greedy algorithms find it — **Kruskal's** (sort edges, add if no cycle, via **union-find** from Topic 21) and **Prim's** (grow a tree, always take the cheapest crossing edge, via a **min-heap** from Topic 10) — and both are proven optimal by the elegant **cut property**. This is network/infrastructure design, clustering, and TSP approximation.

---

## 1. What Is It?

### Formal definition
A **spanning tree** of a connected graph with `V` vertices is a subgraph that is a **tree** (connected, acyclic) and includes **all** `V` vertices — so it has exactly **`V−1` edges**. A **minimum spanning tree (MST)** is a spanning tree of **minimum total edge weight**. It is defined for **connected, undirected, weighted** graphs.

### Intuition
You have houses (vertices) and possible cables between them, each with a cost (edge weight). You want **every house connected** (directly or indirectly) for the **least total cost** — and you'd never include a redundant cable that forms a loop (that's wasted money). The result is a tree that touches everything as cheaply as possible.

### Real-world analogy
- **Laying the least cable / pipe / road** to connect all buildings or cities.
- **Network backbone design** — minimum-cost links keeping every node reachable.
- **Circuit board wiring** — connect all pins with minimum total wire.
- **Clustering** — cut the most expensive MST edges to split points into well-separated groups.

### Why it exists
1. **Minimize connection cost** — the canonical "link everything for the least total cost" problem.
2. **Two clean greedy solutions** — both Kruskal's and Prim's are simple, fast, and **provably optimal** (a rare combination).
3. **A building block** — MSTs underpin clustering (single-linkage), metric-TSP 2-approximation, image segmentation, and network reliability.
4. **It showcases the cut property** — one of the most beautiful "greedy is optimal" theorems in algorithms.

---

## 2. Core Theory

### 2.1 Spanning tree = V−1 edges (link to Topic 11)
A spanning tree connects all `V` vertices with no cycle, so by the tree characterization (Topic 17/11) it has **exactly `V−1` edges**. Fewer → disconnected; more → a cycle. An MST is the cheapest such tree. It is **not necessarily unique** (ties allow several), but it is **unique when all edge weights are distinct** (§11.4). A **disconnected** graph has no spanning tree — only a **minimum spanning forest** (an MST per component).

### 2.2 Two greedy algorithms (both optimal)
- **Kruskal's** — *edge-centric*: sort all edges by weight; scan ascending, **adding an edge iff it connects two different components** (i.e., doesn't form a cycle), tracked with **union-find** (Topic 21). Stop after `V−1` edges.
- **Prim's** — *vertex-centric*: start from any vertex and **grow one tree**, repeatedly adding the **minimum-weight edge that crosses from the tree to a non-tree vertex** (the "cut"), tracked with a **min-heap** (Topic 10). Stop when all `V` vertices are included.

### 2.3 The cut property (the master theorem)
> For **any cut** (a partition of the vertices into two non-empty sets `S` and `V∖S`), the **minimum-weight edge crossing the cut belongs to some MST**. (If weights are distinct, it belongs to *every* MST.)

This single theorem proves **both** algorithms correct: each step of Kruskal's and Prim's adds a **minimum crossing edge of some cut**, so every chosen edge is safe (§11.1).

### 2.4 The cycle property (the dual)
> For **any cycle**, the **maximum-weight edge in the cycle is in no MST** (you can always drop it and reconnect via the rest of the cycle more cheaply or equally).

This is exactly why Kruskal's can safely **skip** an edge that would close a cycle: that edge is the heaviest on its cycle (it's added last among them) (§11.2).

### 2.5 MST ≠ shortest-path tree (a critical distinction)
An MST minimizes the **total weight of the tree**; a **shortest-path tree** (Dijkstra, Topic 22) minimizes the **distance from a single source** to every vertex. These are **different objectives** and often produce **different trees**. Prim's *looks* like Dijkstra (grow from a vertex with a heap), but the heap key differs: **Prim uses the edge weight to the tree**, **Dijkstra uses the accumulated distance from the source**. Don't conflate them.

### 2.6 Choosing Kruskal vs Prim
- **Kruskal's** dominates cost is **sorting edges** → great for **sparse** graphs (small `E`), and natural with an **edge list**.
- **Prim's** with a binary heap is O(E log V); with an **adjacency matrix** it's O(V²), which **wins for dense** graphs (`E ≈ V²`), where sorting all edges is wasteful.

---

## 3. Visual Understanding

### 3.1 A graph and its MST
```
GRAPH (undirected, weighted)            MST (total weight 1 + 2 + 3 = 6)
     A ──4── B                              A        B
     │      ╱│                              │       ╱│
     1   2 ╱ 3                  ───▶         1    2 ╱ 3
     │   ╱   │                              │   ╱   │
     C ──5── D                              C       D
edges: AB=4 AC=1 BC=2 BD=3 CD=5        chosen: AC=1, BC=2, BD=3
                                       skipped: AB=4 (cycle), CD=5 (cycle)
spanning tree = all 4 vertices, V−1 = 3 edges, no cycle, minimum total cost
```

### 3.2 Kruskal's — sort, add if no cycle
```
sorted edges: AC1, BC2, BD3, AB4, CD5
AC1: A,C different components → ADD       components: {A,C} {B} {D}
BC2: B,C different            → ADD       {A,B,C} {D}
BD3: B,D different            → ADD       {A,B,C,D}   ← V−1 = 3 edges → DONE
AB4: A,B SAME component       → skip (cycle)
CD5: C,D SAME component       → skip (cycle)
MST = {AC1, BC2, BD3}, weight 6
```

### 3.3 Prim's — grow the tree across the cut
```
start at A.  tree = {A};  crossing edges (in heap): AB4, AC1
pop AC1 (cheapest)  → add C ; tree {A,C} ; push BC2, CD5
pop BC2 (cheapest)  → add B ; tree {A,B,C} ; push BD3
pop BD3             → add D ; tree {A,B,C,D}  → all in → DONE
MST = {AC1, BC2, BD3}, weight 6   (same here; may differ from Kruskal on ties)
```

### 3.4 The cut property in one picture
```
cut: S = {A, C}   |   V∖S = {B, D}
edges CROSSING the cut: AB4, BC2, CD5
minimum crossing edge = BC2  →  BC2 is in SOME MST  (cut property)
Kruskal & Prim each just repeatedly pick a minimum crossing edge of some cut.
```

---

## 4. Python Implementation

### 4.1 Kruskal's — sort edges + union-find (Topic 21)

```python
class UnionFind:                              # union by rank + path halving (Topic 21)
    def __init__(self, n):
        self.parent = list(range(n))
        self.rank = [0] * n
    def find(self, x):
        while self.parent[x] != x:
            self.parent[x] = self.parent[self.parent[x]]   # path halving
            x = self.parent[x]
        return x
    def union(self, x, y):
        rx, ry = self.find(x), self.find(y)
        if rx == ry:
            return False                       # same component → adding would cycle
        if self.rank[rx] < self.rank[ry]:
            rx, ry = ry, rx
        self.parent[ry] = rx
        if self.rank[rx] == self.rank[ry]:
            self.rank[rx] += 1
        return True

def kruskal(n, edges):
    """edges = list of (weight, u, v). Returns (total_weight, mst_edges). O(E log E)."""
    edges.sort()                              # ascending by weight (the dominant cost)
    uf = UnionFind(n)
    total, mst = 0, []
    for w, u, v in edges:
        if uf.union(u, v):                    # union succeeds ⇒ no cycle ⇒ keep edge
            total += w
            mst.append((u, v, w))
            if len(mst) == n - 1:             # spanning tree complete
                break
    return (total, mst) if len(mst) == n - 1 else (None, mst)   # None ⇒ disconnected
```

### 4.2 Prim's — grow a tree with a min-heap (lazy)

```python
import heapq

def prim(graph, n, start=0):
    """graph[u] = list of (v, weight). Returns total MST weight (or None if disconnected)."""
    visited = [False] * n
    heap = [(0, start)]                       # (edge weight into the tree, vertex)
    total, count = 0, 0
    while heap and count < n:
        w, u = heapq.heappop(heap)
        if visited[u]:                        # LAZY deletion: already in the tree → skip
            continue
        visited[u] = True                     # u joins the tree via its cheapest edge
        total += w
        count += 1
        for v, wt in graph[u]:                # push edges crossing the new cut
            if not visited[v]:
                heapq.heappush(heap, (wt, v))
    return total if count == n else None      # count < n ⇒ graph disconnected
```
**Why the heap key is `wt` (edge weight), not a running sum:** Prim's adds the **cheapest single edge** connecting the tree to a new vertex — that's the cut property in action. Using an accumulated distance instead would compute a *shortest-path tree* (Dijkstra), which is a different thing entirely.

### 4.3 Prim's with an adjacency matrix — O(V²) for dense graphs

```python
def prim_matrix(matrix, n):
    """matrix[u][v] = weight (0 if no edge). O(V²) — best when E ≈ V² (dense)."""
    INF = float('inf')
    in_mst = [False] * n
    key = [INF] * n                           # cheapest edge connecting v to the tree
    key[0] = 0
    total = 0
    for _ in range(n):
        u = min((v for v in range(n) if not in_mst[v]), key=lambda v: key[v])  # O(V)
        in_mst[u] = True
        total += key[u]
        for v in range(n):                    # relax keys of u's neighbors — O(V)
            if not in_mst[v] and 0 < matrix[u][v] < key[v]:
                key[v] = matrix[u][v]
    return total
```

### 4.4 Application — Min Cost to Connect All Points (complete graph, Prim direct)

```python
import heapq

def min_cost_connect_points(points):
    """Complete graph on points; edge weight = Manhattan distance. Prim avoids O(n²) edge storage."""
    n = len(points)
    visited = [False] * n
    heap = [(0, 0)]                           # (cost, point index)
    total, count = 0, 0
    while heap and count < n:
        cost, u = heapq.heappop(heap)
        if visited[u]:
            continue
        visited[u] = True
        total += cost
        count += 1
        ux, uy = points[u]
        for v in range(n):                    # generate crossing edges on the fly
            if not visited[v]:
                d = abs(ux - points[v][0]) + abs(uy - points[v][1])
                heapq.heappush(heap, (d, v))
    return total
```

### 4.5 Python tricks & gotchas

| Pattern / pitfall | Note |
|---|---|
| Kruskal: `edges.sort()` then union-find | sorting dominates → O(E log E); union returns False ⇒ skip (cycle) |
| Prim: heap key = **edge weight**, not running sum ⚠️ | otherwise you get Dijkstra (shortest-path tree), not an MST |
| Prim **lazy deletion** | push all crossing edges, skip stale pops (`if visited[u]: continue`) |
| stop at **`V−1` edges** (Kruskal) / **V vertices** (Prim) | the spanning condition |
| **disconnected graph** ⚠️ | Kruskal: `< V−1` edges added; Prim: `count < V` → no MST (use a forest) |
| **maximum** spanning tree | negate weights (or sort descending) |
| dense graph | use **Prim with a matrix** (O(V²)), not edge-sorting |
| complete/implicit graph | run **Prim directly**, generating edges on the fly (avoid storing O(V²) edges) |
| reuse union-find | the same DSU powers Kruskal and connectivity checks |

---

## 5. Complexity Analysis

| Algorithm | Time | Space | Best for |
|---|---|---|---|
| **Kruskal's** | **O(E log E) = O(E log V)** | O(V) (union-find) | **sparse** graphs (edge list) |
| **Prim's** (binary heap) | **O(E log V)** | O(V + E) | sparse-to-medium graphs |
| **Prim's** (adjacency matrix) | **O(V²)** | O(V²) | **dense** graphs (`E ≈ V²`) |
| Prim's (Fibonacci heap) | O(E + V log V) | O(V) | theoretical / very dense |
| Borůvka's | O(E log V) | O(V) | parallel implementations |

**Why these bounds:**
- **Kruskal's** is dominated by **sorting** the `E` edges → **O(E log E)**; since `E ≤ V²`, `log E = O(log V)`, so it's also written O(E log V). The union-find work is `O(E·α(V))` — negligible.
- **Prim's with a heap** pushes/pops up to `O(E)` edge entries, each O(log V) → **O(E log V)**.
- **Prim's with a matrix** does `V` iterations, each scanning all `V` vertices to pick the min and relax keys → **O(V²)** (no heap), which beats `O(E log V)` when `E ≈ V²`.

**Kruskal vs Prim:**

| | **Kruskal's** | **Prim's** |
|---|---|---|
| Approach | sort edges, add if no cycle | grow a tree, add cheapest crossing edge |
| Core structure | **union-find** | **min-heap** (or matrix scan) |
| Natural representation | **edge list** | adjacency list / matrix |
| Best for | **sparse** (`E` small) | **dense** (`E ≈ V²`, with a matrix) |
| Builds | a **forest** that merges into one tree | one continuously **growing tree** |
| Correctness via | cycle property (skip the heaviest on a cycle) | cut property (cheapest crossing edge) |

---

## 6. Dry Runs

### 6.1 Kruskal's (edges: 0-1 w4, 0-2 w1, 1-2 w2, 1-3 w3, 2-3 w5)

```
sorted by weight: (1,0,2), (2,1,2), (3,1,3), (4,0,1), (5,2,3)
(1,0,2): union(0,2) True → add ; components {0,2}{1}{3} ; total=1
(2,1,2): union(1,2) True → add ; {0,1,2}{3} ; total=3
(3,1,3): union(1,3) True → add ; {0,1,2,3} ; total=6 ; 3 edges = V−1 → STOP
(4,0,1): would-be union(0,1) → same set → skip (cycle)
MST edges {0-2,1-2,1-3}, total weight 6
```

### 6.2 Prim's on the same graph (start 0)

```
heap [(0,0)] ; visited none
pop (0,0)  → add 0 ; push (4,1),(1,2)            total 0
pop (1,2)  → add 2 ; push (2,1),(5,3)            total 1   heap: (2,1),(4,1),(5,3)
pop (2,1)  → add 1 ; push (3,3)                  total 3   heap: (3,3),(4,1 stale),(5,3)
pop (3,3)  → add 3                               total 6   all 4 vertices in → DONE
pop (4,1),(5,3) → visited → skipped (lazy)
MST total weight 6  (same set as Kruskal here)
```

### 6.3 Cut property check

```
cut S={0,2}, V∖S={1,3} ; crossing edges: 0-1(4), 1-2(2), 2-3(5)
minimum crossing = 1-2(2) → guaranteed to be in some MST ✓ (it is)
```

---

## 7. Patterns Recognition

### 7.1 The MST signals

| Pattern | Trigger / clue | Use |
|---|---|---|
| **Connect all at minimum cost** | "minimum cost to connect all cities/points/nodes" | MST (Kruskal or Prim) |
| **Least infrastructure** | "minimum cable/wire/pipe/road/length to link everything" | MST |
| **Literal MST** | "minimum spanning tree", "spanning tree of least weight" | Kruskal / Prim |
| **Max-spacing clustering** | "split into k clusters maximizing separation" | MST, remove the `k−1` heaviest edges |
| **Critical / redundant connections (weighted)** | "which links are essential", "min cost keeping connectivity" | MST + edge analysis |
| **Approximate TSP (metric)** | "near-optimal tour" | MST-based 2-approximation |

### 7.2 Keywords & hidden clues
- "**minimum cost to connect** all X", "**connect all** cities/points/computers **cheaply**" → **MST**.
- "**least amount of cable/wire/pipe/road**", "**minimum total length** to link everything" → MST.
- "**minimum spanning tree**" (explicit) → Kruskal or Prim.
- "**maximize spacing between k clusters**", "**single-linkage clustering**" → MST then cut the heaviest edges.
- "complete graph on points, **distance** as cost" → **Prim run directly** (don't store O(V²) edges).
- *Critical anti-signal:* "shortest path **from a source**" or "minimum **distance to every node**" → that's a **shortest-path tree** (Dijkstra, Topic 22), **not** an MST.

### 7.3 The golden MST rules
> **"Connect everything for the least total cost" → MST.** Use **Kruskal** (sort edges + union-find) for **sparse** graphs, **Prim** (heap, or a matrix for dense) for **dense** ones. Both are justified by the **cut property** (cheapest crossing edge is safe). Two reminders: an MST has **`V−1` edges**, and it is **not** a shortest-path tree.

---

## 8. Interview Mastery

### 8.1 Frequently asked questions
- **Min Cost to Connect All Points** — complete graph + Prim (or Kruskal); the canonical MST problem.
- **Connecting Cities With Minimum Cost** — Kruskal/Prim; detect impossibility (disconnected).
- **Optimize Water Distribution in a Village** — MST with a **virtual node** for in-village wells (model the "well" option as an edge to a super-source).
- **Min Cost to Supply Water / Find Critical and Pseudo-Critical Edges in an MST** — MST + per-edge analysis.
- **Connect the graph for least cost** variants — MST modeling.

### 8.2 Follow-up questions to anticipate
- "**Kruskal or Prim** here — and why?" → Kruskal for sparse / edge lists; Prim (matrix) for dense.
- "Prove it's optimal." → the **cut property** (every chosen edge is the min across some cut).
- "What if the graph is **disconnected**?" → no MST; return a spanning **forest** / report impossibility.
- "Are MSTs **unique**?" → unique iff all edge weights are **distinct**.
- "Find the **maximum** spanning tree." → negate weights / sort descending.
- "**Second-best MST** / critical edges?" → exclude/force each MST edge and recompute, or use cut/cycle reasoning.
- "How is Prim **different from Dijkstra**?" → MST objective (edge weight to tree) vs shortest-path objective (distance from source).

### 8.3 Edge cases to handle proactively
- **Single vertex** (MST weight 0, 0 edges) / **two vertices** (the one connecting edge).
- **Disconnected** graph → **minimum spanning forest**, or "impossible."
- **Equal weights / ties** → multiple valid MSTs (same total weight).
- **Already-connected** subsets → Kruskal skips cycle edges.
- **Self-loops / parallel edges** → ignore self-loops; keep the min parallel edge.
- **Complete / implicit graphs** → generate edges on the fly (Prim) to avoid O(V²) storage.

### 8.4 Traps & common mistakes

| Mistake | Fix |
|---|---|
| Treating MST as a **shortest-path tree** | different objective — MST = min total weight |
| Prim's heap key = accumulated distance | use the **edge weight** to the tree (else it's Dijkstra) |
| Forgetting the **cycle/`V−1`** stop condition | stop after `V−1` edges (Kruskal) / `V` vertices (Prim) |
| Ignoring a **disconnected** graph | check edge/vertex count → forest or impossible |
| Sorting all edges on a **dense** graph | use **Prim with a matrix** (O(V²)) |
| Storing O(V²) edges for a complete graph | run **Prim directly**, generating edges on the fly |
| Not reusing union-find / re-implementing it wrong | use the optimized DSU (Topic 21) |
| Assuming the MST is unique with ties | unique **only** with distinct weights |

### 8.5 Phrases that score points
- "This is 'connect all at minimum cost' → an **MST**; I'll use **Kruskal** (sort + union-find) since the graph is sparse."
- "Both algorithms are correct by the **cut property** — the cheapest edge crossing any cut is in some MST."
- "Prim resembles Dijkstra but the key is the **edge weight to the tree**, not the distance from a source — different objectives."
- "It's a complete graph on points, so I'll run **Prim directly**, generating edges on the fly to avoid O(V²) memory."

---

## 9. Variations

### 9.1 Kruskal vs Prim (recap)
Edge-centric (sort + union-find, sparse) vs vertex-centric (grow + heap/matrix, dense). Same result, different cost profiles.

### 9.2 Borůvka's algorithm
Each round, **every component selects its cheapest outgoing edge** and they all merge simultaneously. O(E log V), and **naturally parallel** — useful in distributed/GPU settings and as a building block in advanced MST algorithms.

### 9.3 Maximum spanning tree
**Negate** edge weights (or sort descending) and run the same algorithm — used in clustering and reliability (maximize total link quality).

### 9.4 Minimum spanning forest
For a **disconnected** graph, compute an MST per connected component — exactly what Kruskal produces (it just never reaches `V−1` edges).

### 9.5 Second-best MST & critical/pseudo-critical edges
The **second-best MST** differs from the MST by swapping one edge; find it by forcing/excluding edges and recomputing (or via cycle reasoning). **Critical** edges appear in *every* MST; **pseudo-critical** edges appear in *some* — found by including/excluding each edge and comparing the MST weight.

### 9.6 Related (harder) problems
- **Steiner tree** — connect a *subset* of vertices (may add extra "Steiner" points) at min cost; **NP-hard** (MST is a special case).
- **Degree-constrained MST** — bound each vertex's degree; NP-hard in general.
- **Bottleneck spanning tree** — minimize the *maximum* edge (the MST also minimizes the bottleneck).

### 9.7 Trade-offs at a glance

| Want | Choose |
|---|---|
| MST, sparse graph / edge list | **Kruskal** (sort + union-find) |
| MST, dense graph | **Prim** with an adjacency matrix (O(V²)) |
| MST, complete/implicit graph | **Prim** generating edges on the fly |
| Parallel MST | Borůvka's |
| Maximum spanning tree | negate weights |
| Disconnected input | minimum spanning **forest** |
| Connect only a subset | Steiner tree (NP-hard) |

---

## 10. Connections

```
MINIMUM SPANNING TREES (Topic 23)  ── cheapest connecting tree, V−1 edges ──┐
   │                                                                         │
   ├── a spanning Tree (11) of a connected, undirected, weighted Graph (17)  │
   │                                                                         │
   ├── KRUSKAL'S: sort edges + Union-Find (21) to skip cycles (cycle property)
   ├── PRIM'S:    grow a tree + min-Heap (10) across the cut (cut property)   │
   │                                                                         │
   ├── Prim ≈ Dijkstra (Shortest Paths 22) in STRUCTURE, but DIFFERENT goal  │
   │       (edge weight to tree  vs  distance from source)                   │
   │                                                                         │
   ├── canonical GREEDY algorithm (25); optimality via the cut property/matroids
   │                                                                         │
   └── APPLICATIONS: network design, single-linkage clustering, metric-TSP 2-approx
```

**Mantra:** *Connect everything cheapest → MST. Kruskal (sort + union-find) for sparse, Prim (heap/matrix) for dense. Both safe by the cut property: the cheapest edge crossing any cut is in some MST. An MST has V−1 edges and is NOT a shortest-path tree.*

---

## 11. Mathematical Foundation

### 11.1 The cut property (exchange-argument proof)
**Claim:** for any cut `(S, V∖S)`, a minimum-weight crossing edge `e` is in some MST. **Proof:** take any MST `T`. If `e ∈ T`, done. Otherwise, adding `e` to `T` creates exactly one **cycle**; since `e` crosses the cut, this cycle must cross the cut **again** via some other edge `e'` (a cycle crossing a cut does so an even number of times). Because `e` is a **minimum** crossing edge, `w(e) ≤ w(e')`. Swap: `T' = T − e' + e` is still a spanning tree, with `weight(T') = weight(T) − w(e') + w(e) ≤ weight(T)`. So `T'` is also an MST and contains `e`. ∎ Both Kruskal's (adding the next-lightest edge that joins two components — the minimum across the cut separating them) and Prim's (the lightest edge leaving the current tree) repeatedly add such safe edges.

### 11.2 The cycle property
**Claim:** the unique maximum-weight edge `e` of any cycle is in no MST. **Proof:** suppose an MST `T` contains `e`. Removing `e` splits `T` into two components; the cycle through `e` provides another edge `e''` reconnecting them with `w(e'') < w(e)` (since `e` is the strict max of the cycle). Then `T − e + e''` is a spanning tree of **smaller** weight — contradicting `T`'s minimality. ∎ This justifies Kruskal **skipping** a cycle-closing edge: scanned in ascending order, that edge is the heaviest on its cycle.

### 11.3 Why greedy is optimal (matroid view, briefly)
The sets of edges that form **forests** of a graph constitute a **graphic matroid**, and the greedy algorithm is provably optimal for finding a minimum-weight **maximal independent set** (a spanning tree) in any matroid. Kruskal's is the textbook matroid-greedy; the cut/cycle properties are the concrete manifestation of the matroid **exchange axiom**.

### 11.4 Uniqueness with distinct weights
If **all edge weights are distinct**, the MST is **unique**. Sketch: for every cut, the minimum crossing edge is now *strictly* smallest, so by the cut property it lies in **every** MST; likewise every cycle's max edge is excluded from every MST. These forced inclusions/exclusions pin down a single tree. (Ties can create multiple MSTs of equal total weight.)

### 11.5 Why a spanning tree has exactly V−1 edges
A tree on `V` vertices has exactly `V−1` edges (Topic 17 §11.3). A spanning tree includes all `V` vertices and is a tree, so it has `V−1` edges: with fewer it can't be connected (you'd need at least `V−1` to link `V` vertices), and with more it must contain a cycle. This is why both algorithms terminate precisely at `V−1` chosen edges.

---

## 12. Problem-Solving Framework

```
STEP 1 — IS IT "CONNECT EVERYTHING AT MINIMUM COST"?
   "Minimum cost / least cable / connect all points/cities" with a connected,
   undirected, WEIGHTED graph → MST.
   (If it's "shortest path FROM a source" or "min distance to each node" → that's
   Dijkstra/shortest paths, Topic 22 — NOT an MST.)

STEP 2 — MODEL THE GRAPH
   Vertices = things to connect; edges = possible links with costs. Options like
   "build a well here" → an edge to a virtual super-source. Complete graph on
   points → distances as edge weights.

STEP 3 — PICK THE ALGORITHM
   sparse / edge list      → KRUSKAL (sort edges + union-find)
   dense (E ≈ V²)          → PRIM with an adjacency matrix (O(V²))
   complete / implicit     → PRIM, generating edges on the fly (avoid O(V²) storage)
   parallel                → Borůvka's
   maximum spanning tree   → negate weights

STEP 4 — RUN IT
   Kruskal: sort; for each edge, union if it joins two components; stop at V−1 edges.
   Prim: heap of crossing edges (key = EDGE WEIGHT); pop the cheapest to a new vertex;
   stop at V vertices. Track total weight (and edges if needed).

STEP 5 — ANSWER & VERIFY
   Total weight / the edge set. Edges: single vertex, disconnected (forest/impossible),
   ties (non-unique), self-loops/parallel edges. Confirm V−1 edges and the right
   complexity (sort-dominated vs O(V²)).
```

---

## 13. Practice Problems

### Easy
1. **Min Cost to Connect All Points.** *Why here:* the canonical MST on a complete graph. *Key insight:* edge weight = Manhattan distance; run **Prim directly** (or Kruskal) — answer is the MST weight.
2. **Connecting Cities With Minimum Cost.** *Why here:* straightforward Kruskal/Prim with an impossibility check. *Key insight:* if fewer than `V−1` edges can be added, the graph is disconnected → −1.
3. **Find if a spanning tree exists (connectivity + weights).** *Why here:* MST feasibility. *Key insight:* an MST exists iff the graph is connected.
4. **Maximum spanning tree of a small graph.** *Why here:* the negation trick. *Key insight:* negate weights (or sort descending) and run the usual algorithm.

### Medium
5. **Optimize Water Distribution in a Village.** *Why here:* MST with a **virtual node**. *Key insight:* model each in-village well as an edge from a super-source (node 0) to that house, then run MST over `V+1` nodes.
6. **Min Cost to Connect Sticks / merge-cost variants.** *Why here:* greedy-with-a-heap cousin of MST thinking. *Key insight:* repeatedly combine the two cheapest (a Huffman-like greedy, Topic 25).
7. **Number of Operations to Make Network Connected (weighted variant).** *Why here:* components + spanning logic. *Key insight:* you need `components − 1` connecting edges, feasible iff enough spare edges.
8. **Kruskal vs Prim on the same instance.** *Why here:* see both build the same-weight tree. *Key insight:* MSTs can differ structurally on ties but share the total weight.

### Hard
9. **Find Critical and Pseudo-Critical Edges in MST.** *Why here:* per-edge MST analysis. *Key insight:* **critical** = excluding it raises the MST weight (or disconnects); **pseudo-critical** = forcing it in still yields an MST of the same weight.
10. **Second-Best Minimum Spanning Tree.** *Why here:* the near-MST. *Key insight:* it differs from the MST by exactly one edge swap; force-exclude each MST edge and recompute (or use cycle-max reasoning).
11. **Max-spacing k-clustering.** *Why here:* MST as a clustering tool. *Key insight:* build the MST, then **remove the `k−1` heaviest edges** → `k` clusters maximizing the minimum inter-cluster distance.
12. **Connect all points with constraints (e.g., some edges pre-built / forbidden).** *Why here:* constrained MST. *Key insight:* pre-union forced edges (cost 0 / mandatory) and skip forbidden ones, then run Kruskal on the rest.

**Difficulty progression:** Easy = vanilla MST and the negation/feasibility tricks → Medium = virtual-node modeling and recognizing MST vs other greedy-with-heap problems → Hard = critical/second-best edge analysis and MST-based clustering / constrained MSTs.

---

## 14. Revision Notes

### ⏱️ 1-Minute Revision
- MST = **cheapest set of edges connecting all vertices**, no cycle, exactly **`V−1` edges** (connected, undirected, weighted graph).
- **Kruskal:** sort edges, add if it joins two components (**union-find**), stop at `V−1`. O(E log E) → **sparse**.
- **Prim:** grow a tree, add the **cheapest crossing edge** (**min-heap**), stop at `V` vertices. O(E log V) / O(V²) matrix → **dense**.
- Both are correct by the **cut property** (cheapest crossing edge is safe).
- **MST ≠ shortest-path tree;** Prim's key is the **edge weight**, not distance from a source.

### ⏳ 5-Minute Revision
- **Spanning tree:** connected + acyclic + all `V` vertices ⇒ `V−1` edges. MST = min total weight; **unique iff distinct weights**.
- **Kruskal:** edge-centric; `edges.sort()` + DSU; `union` False ⇒ skip (cycle property). O(E log E).
- **Prim:** vertex-centric; heap of (edge weight, vertex), lazy deletion; matrix version O(V²) for dense graphs.
- **Cut property:** min crossing edge of any cut ∈ some MST (proof: exchange argument). **Cycle property:** max edge of any cycle ∉ any MST.
- **Choose:** sparse/edge list → Kruskal; dense → Prim+matrix; complete/implicit → Prim on-the-fly; parallel → Borůvka; max ST → negate.
- **Disconnected** → spanning **forest** / impossible. Ties → multiple MSTs (same total).
- **Traps:** confusing with shortest-path tree; Prim key = distance; missing the `V−1`/`V` stop; ignoring disconnection; sorting edges on dense graphs.

### 🎯 Interview Cheat Sheet

| Situation | Say / Do |
|---|---|
| "Connect all at minimum cost" | **MST** (Kruskal or Prim). |
| Sparse graph / edge list | **Kruskal** (sort + union-find). |
| Dense graph (E ≈ V²) | **Prim** with an adjacency matrix (O(V²)). |
| Complete graph on points | **Prim** generating edges on the fly. |
| "Build a well / facility option" | add a **virtual super-source** edge. |
| Prove optimality | the **cut property** (min crossing edge is safe). |
| Maximum spanning tree | **negate** weights. |
| Disconnected input | minimum spanning **forest** / impossible. |
| MST vs Dijkstra | min total weight vs min distance from a source. |
| Cluster into k groups | MST, remove the **k−1 heaviest** edges. |

**Golden rules:**
1. MST = **minimum-weight tree connecting all vertices** (`V−1` edges, no cycle).
2. **Kruskal** (sort + union-find, sparse) and **Prim** (heap/matrix, dense) — both greedy, both optimal.
3. Correctness = the **cut property** (cheapest edge crossing any cut is in some MST).
4. **MST is not a shortest-path tree** — Prim's key is the **edge weight to the tree**, not distance.
5. **`V−1` edges**; disconnected → a **forest**; distinct weights → a **unique** MST.

---

*End of Topic 23 — Minimum Spanning Trees. Type `CONTINUE` for Topic 24 — Dynamic Programming: optimal substructure & overlapping subproblems, memoization vs tabulation, and the canonical DP patterns (knapsack, LIS, LCS, grid, interval, and more) that turn exponential brute force into polynomial time.*
