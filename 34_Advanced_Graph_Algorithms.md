# 📚 The Complete DSA Handbook — Python-First

> A single, synthesized knowledge base for **interview preparation**, **competitive programming**, and **long-term mastery**. Python-first, beginner → advanced. Each file = one topic, same 14-section structure throughout.

**Roadmap progress**

| # | Topic | Status |
|---|-------|--------|
| 01–05 | Big-O · Recursion · Arrays · Strings · Hashing | ✅ done |
| 06–09 | Linked Lists · Stacks · Queues · Deques | ✅ done |
| 10–13 | Heaps · Trees · BST · Balanced Trees | ✅ done |
| 14–16 | Tries · Segment Trees · Fenwick Trees | ✅ done |
| 17–23 | Graphs · BFS · DFS · Topo · Union-Find · Shortest Paths · MST | ✅ done |
| 24–28 | DP · Greedy · Backtracking · Divide & Conquer · Bit Manipulation | ✅ done |
| 29–33 | Sliding Window · Two Pointers · Binary Search · Monotonic Stack · Monotonic Queue | ✅ done |
| **34** | **Advanced Graph Algorithms** | ✅ **this file** |
| 35 | String Algorithms | ⬜ next (type `CONTINUE`) |
| 36–37 | … (Computational Geometry → Mathematical Algorithms) | ⬜ |

---

# Topic 34 — Advanced Graph Algorithms

> **The graph algorithms that go beyond traversal: decomposing structure and routing capacity.** Three pillars. (1) **Strongly connected components (SCC)** — collapse a directed graph into its maximal mutually-reachable clusters, in O(V+E), via **Kosaraju** (two DFS passes on the graph and its transpose) or **Tarjan** (one DFS with *low-link* values). (2) **Bridges and articulation points** — the single edges/vertices whose removal disconnects an undirected graph, found with the same **DFS low-link** machinery. (3) **Maximum flow / minimum cut** — push as much "flow" from a source to a sink as the edge capacities allow, with **Ford–Fulkerson / Edmonds–Karp / Dinic**, underpinned by the **max-flow min-cut theorem** that ties the largest flow to the cheapest set of edges to sever. All three build directly on DFS/BFS (Topics 18–19) and turn "explore the graph" into "understand and optimize the graph".

---

## 1. What Is It?

### Formal definition
This topic covers three classical structural/optimization problems on graphs:
- A **strongly connected component (SCC)** of a directed graph is a **maximal** set of vertices in which **every vertex can reach every other**. SCCs partition the vertices; contracting each SCC to a node yields the **condensation**, which is a **DAG**.
- A **bridge** (cut edge) is an edge whose removal **increases the number of connected components**; an **articulation point** (cut vertex) is a vertex whose removal does the same. They identify the **single points of failure** in an undirected graph.
- A **flow network** is a directed graph with non-negative edge **capacities**, a **source `s`**, and a **sink `t`**. A **flow** assigns to each edge a value `0 ≤ f(e) ≤ cap(e)` with conservation (in = out) at every non-`s,t` vertex; the **maximum flow** is the largest total leaving `s`. The **minimum cut** is the cheapest set of edges whose removal disconnects `s` from `t`.

### Intuition
- **SCC:** in a one-way road network, an SCC is a neighborhood where you can drive from any corner to any other and back. The condensation answers "which neighborhoods can reach which" at a coarse level (and that map has no cycles).
- **Bridges/articulation points:** picture a network of two-way roads. A **bridge** is a road that, if it floods, splits the map into pieces; an **articulation point** is an intersection whose closure does the same. They are exactly the places a DFS "cannot get around" via an alternate (back-edge) route.
- **Max-flow:** think of pipes with capacity limits carrying water from a reservoir (`s`) to a city (`t`). The max flow is the most water you can push; the **min cut** is the narrowest "throat" of pipes that bottlenecks it — and (remarkably) the two numbers are **equal**.

### Real-world analogy
- **SCC** → mutually-following clusters in a social network; module groups in a codebase with circular imports; web pages that all link to each other.
- **Bridges** → a single inter-office network cable whose failure isolates a branch; **articulation points** → a router whose outage splits the LAN.
- **Max-flow / min-cut** → maximum throughput of a logistics or traffic network; **bipartite matching** (job assignment), **image segmentation** (min cut), and **project selection** all reduce to flow.

### Why it exists
1. **Coarse structure of directed graphs.** SCC decomposition + condensation lets you run DAG algorithms (topological order, DP, 2-SAT) on graphs that *aren't* DAGs.
2. **Reliability analysis.** Bridges and articulation points pinpoint where a network is fragile — essential for redundancy planning.
3. **Optimization, not just reachability.** Max-flow/min-cut solves a large family of assignment, scheduling, and partitioning problems by reduction.
4. **2-SAT and logic.** Strong connectivity decides satisfiability of 2-CNF formulas in linear time (`x` and `¬x` in the same SCC ⇒ unsatisfiable).

---

## 2. Core Theory

### 2.1 SCC — the key facts
- The **"can reach" relation in both directions** is an equivalence relation; its classes are the SCCs, so they **partition** `V`.
- Contracting each SCC into one node gives the **condensation graph**, which is **acyclic** (a cycle among SCCs would merge them).
- Both linear-time algorithms exploit a deep fact: **a directed graph and its transpose `Gᵀ` have the same SCCs** (reversing every edge keeps mutual reachability).

### 2.2 Kosaraju's algorithm (two passes, transpose)
1. **First DFS** on `G`, pushing each vertex onto a stack **when it finishes** (post-order).
2. Build the **transpose** `Gᵀ` (reverse every edge).
3. **Second DFS** on `Gᵀ`, popping vertices in **decreasing finish order**; each DFS tree is exactly one **SCC**.

Why it works (sketch, full proof §11.1): the vertex with the **largest finish time** lies in a **source SCC** of the condensation; in `Gᵀ` that SCC becomes a **sink**, so a DFS from it cannot escape and collects exactly that SCC. Peeling proceeds in reverse-topological order of the condensation. Cost: two linear DFS passes + transpose → **O(V+E)**.

### 2.3 Tarjan's SCC algorithm (one pass, low-link)
A single DFS maintaining, per vertex `u`:
- `disc[u]` — its **discovery index** (the order DFS first reaches it);
- `low[u]` — the **smallest `disc`** reachable from `u`'s DFS subtree using **tree edges plus at most one back/cross edge to a vertex still on the stack**;
- an explicit **stack** of vertices on the current "open" path, with an `on_stack` flag.

`low[u]` is updated from children (`low[u] = min(low[u], low[v])` for tree edges) and from edges to on-stack vertices (`low[u] = min(low[u], disc[w])`). When DFS finishes `u` and `low[u] == disc[u]`, `u` is an **SCC root**: pop the stack down to and including `u` — those vertices form one SCC. Cost: **O(V+E)**, single pass (often preferred over Kosaraju for that reason).

### 2.4 Bridges and articulation points (undirected low-link)
Run a DFS that builds a **DFS tree**; for each vertex compute `disc[u]` and `low[u]` (here `low[u]` = lowest `disc` reachable from `u`'s subtree via tree edges and back edges, **excluding the edge to the parent**). Then, for a tree edge `u → v` (v a child):
- **Bridge:** `(u, v)` is a bridge **iff `low[v] > disc[u]`** — i.e., `v`'s subtree has **no back edge** climbing above `u`, so cutting `(u,v)` disconnects it.
- **Articulation point (non-root):** `u` is a cut vertex iff it has a child `v` with **`low[v] ≥ disc[u]`** — `v`'s subtree cannot bypass `u`.
- **Articulation point (root):** the DFS root is a cut vertex **iff it has ≥ 2 DFS children**.

The only subtlety is the **parent edge** (don't treat the edge back to your parent as a back edge) and **multi-edges/self-loops** (a duplicate parallel edge is *not* a bridge).

### 2.5 Flow networks — capacities, residuals, augmenting paths
- A **flow** respects capacity (`0 ≤ f ≤ cap`) and **conservation** (flow in = flow out at every internal vertex). Its **value** `|f|` = net flow out of `s`.
- The **residual graph** `G_f` has, for each edge `u→v`, a forward residual capacity `cap(u,v) − f(u,v)` and a **reverse** residual `f(u,v)` (allowing flow to be "pushed back" / cancelled).
- An **augmenting path** is an `s→t` path in `G_f` with all residuals > 0; pushing its **bottleneck** (minimum residual) increases `|f|`. **Max flow** is reached exactly when **no augmenting path exists** (§11.3).

### 2.6 The three flow algorithms

| Algorithm | Augmenting-path rule | Complexity (integer caps) | Note |
|---|---|---|---|
| **Ford–Fulkerson** | *any* path (DFS) | `O(E · |f*|)` | depends on max-flow value; can be slow / non-terminating with irrational caps |
| **Edmonds–Karp** | **shortest** path (BFS) | `O(V · E²)` | always polynomial; BFS guarantees ≥ E/2 augmentations between distance increases |
| **Dinic** | **BFS level graph + DFS blocking flow** | `O(V² · E)`; **`O(E·√V)`** for unit caps / bipartite matching | the practical default for contests |

### 2.7 Max-flow min-cut theorem (the linchpin)
> **The maximum `s–t` flow value equals the minimum `s–t` cut capacity.**

An **`s–t` cut** partitions `V` into `(S, T)` with `s∈S`, `t∈T`; its capacity is the sum of capacities of edges crossing `S→T`. Any flow ≤ any cut (**weak duality**); when augmenting paths run out, the set `S` of vertices reachable from `s` in the residual graph yields a cut whose capacity **equals** the flow (**strong duality**). This single theorem powers bipartite matching (König's theorem), edge/vertex connectivity, and image segmentation.

---

## 3. Visual Understanding

### 3.1 SCCs and the condensation
```
Directed graph:                         Condensation (a DAG):
  1 → 2 → 3 → 1   (SCC A = {1,2,3})         [A] → [B] → [C]
  3 → 4                                       \________→ (no cycle possible)
  4 → 5 → 6 → 4   (SCC B = {4,5,6})
  6 → 7           (SCC C = {7})
SCCs are maximal "drive there and back" clusters; collapsing them is acyclic.
```

### 3.2 Tarjan low-link (SCC root when low == disc)
```
disc:  the order DFS first visits each vertex
low :  lowest disc reachable via subtree + one on-stack back/cross edge
stack: the current open DFS path

when DFS finishes u and low[u] == disc[u]:
   u is an SCC ROOT → pop the stack down to u → that block is one SCC
otherwise low[u] < disc[u]: u can still reach an ancestor → not a root yet
```

### 3.3 Bridge vs non-bridge (the low-link test)
```
   a — b — c            edge (b,c): low[c] > disc[b] (c's subtree can't climb above b)
       |                          ⇒ (b,c) is a BRIDGE
       d ─┐
       │  │  cycle d–e–f–d
       e──f             edges inside the cycle: low ≤ disc of the parent
                                  ⇒ NOT bridges (a back edge bypasses them)
```

### 3.4 Augmenting path and residual reversal
```
s --10--> a --10--> t        push 10 along s→a→t  (bottleneck 10)
s --10--> b --10--> t        push 10 along s→b→t
        a --1--> b           residual now lets a "lend" to b and vice-versa
no s→t path with positive residual remains ⇒ MAX FLOW reached
the residual REVERSE edges let later paths CANCEL earlier suboptimal routing
```

### 3.5 Min cut from the final residual graph
```
after max flow, let S = { vertices reachable from s in the residual graph }
                    T = V \ S
edges crossing S → T are SATURATED (full); their total capacity = max flow value
  s ─sat→ | ─sat→ t      that saturated "throat" IS the minimum cut
```

---

## 4. Python Implementation

### 4.1 Beginner — Kosaraju's SCC (two DFS passes)

```python
from collections import defaultdict

def kosaraju_scc(n, edges):
    """n vertices 0..n-1; edges = list of (u, v) directed. Returns list of SCCs."""
    g, gt = defaultdict(list), defaultdict(list)
    for u, v in edges:
        g[u].append(v)
        gt[v].append(u)                      # transpose

    visited = [False] * n
    order = []                               # vertices by FINISH time (post-order)

    def dfs1(start):                         # iterative to avoid recursion limit
        stack = [(start, iter(g[start]))]
        visited[start] = True
        while stack:
            node, it = stack[-1]
            for nxt in it:
                if not visited[nxt]:
                    visited[nxt] = True
                    stack.append((nxt, iter(g[nxt])))
                    break
            else:
                order.append(node)           # finished → record
                stack.pop()

    for s in range(n):
        if not visited[s]:
            dfs1(s)

    comp = [-1] * n
    sccs = []

    def dfs2(start, label):
        stack = [start]
        comp[start] = label
        members = []
        while stack:
            node = stack.pop()
            members.append(node)
            for nxt in gt[node]:
                if comp[nxt] == -1:
                    comp[nxt] = label
                    stack.append(nxt)
        return members

    for node in reversed(order):             # decreasing finish time
        if comp[node] == -1:
            sccs.append(dfs2(node, len(sccs)))
    return sccs
```

### 4.2 Interview — Tarjan's SCC (single pass, low-link)

```python
import sys

def tarjan_scc(n, adj):
    """adj: list of lists (0-indexed). Returns SCCs in reverse-topological order."""
    sys.setrecursionlimit(1 << 25)
    disc = [-1] * n
    low  = [0] * n
    on_stack = [False] * n
    stack = []
    sccs = []
    timer = 0

    def dfs(u):
        nonlocal timer
        disc[u] = low[u] = timer; timer += 1
        stack.append(u); on_stack[u] = True
        for v in adj[u]:
            if disc[v] == -1:                # tree edge
                dfs(v)
                low[u] = min(low[u], low[v])
            elif on_stack[v]:                # back/cross edge to an open vertex
                low[u] = min(low[u], disc[v])
        if low[u] == disc[u]:                # u is an SCC root
            comp = []
            while True:
                w = stack.pop(); on_stack[w] = False
                comp.append(w)
                if w == u:
                    break
            sccs.append(comp)

    for u in range(n):
        if disc[u] == -1:
            dfs(u)
    return sccs                               # condensation = DAG over these
```

### 4.3 Interview — bridges and articulation points (undirected low-link)

```python
def bridges_and_articulation_points(n, adj):
    """adj: list of lists, undirected (both directions stored).
    Returns (bridges, articulation_points)."""
    disc = [-1] * n
    low  = [0] * n
    bridges = []
    aps = set()
    timer = 0

    def dfs(u, parent):
        nonlocal timer
        disc[u] = low[u] = timer; timer += 1
        children = 0
        for v in adj[u]:
            if v == parent:                  # skip the edge back to parent
                continue
            if disc[v] == -1:                # tree edge
                children += 1
                dfs(v, u)
                low[u] = min(low[u], low[v])
                if low[v] > disc[u]:         # no back edge bypasses (u,v)
                    bridges.append((u, v))
                if parent != -1 and low[v] >= disc[u]:
                    aps.add(u)               # non-root articulation point
            else:                            # back edge
                low[u] = min(low[u], disc[v])
        if parent == -1 and children > 1:    # root with ≥2 DFS children
            aps.add(u)

    for u in range(n):
        if disc[u] == -1:
            dfs(u, -1)
    return bridges, sorted(aps)
```

### 4.4 Optimized — Dinic's max-flow (the contest default)

```python
from collections import deque

class Dinic:
    def __init__(self, n):
        self.n = n
        self.graph = [[] for _ in range(n)]   # graph[u] = list of edge indices
        self.edges = []                       # each edge: [to, capacity]

    def add_edge(self, u, v, cap):
        self.graph[u].append(len(self.edges)); self.edges.append([v, cap])
        self.graph[v].append(len(self.edges)); self.edges.append([u, 0])  # reverse, 0 cap

    def _bfs(self, s, t):
        self.level = [-1] * self.n
        self.level[s] = 0
        q = deque([s])
        while q:
            u = q.popleft()
            for eid in self.graph[u]:
                v, cap = self.edges[eid]
                if cap > 0 and self.level[v] == -1:
                    self.level[v] = self.level[u] + 1
                    q.append(v)
        return self.level[t] != -1            # is t reachable in the level graph?

    def _dfs(self, u, t, pushed):
        if u == t:
            return pushed
        while self.it[u] < len(self.graph[u]):
            eid = self.graph[u][self.it[u]]
            v, cap = self.edges[eid]
            if cap > 0 and self.level[v] == self.level[u] + 1:
                d = self._dfs(v, t, min(pushed, cap))
                if d > 0:
                    self.edges[eid][1] -= d            # forward: use capacity
                    self.edges[eid ^ 1][1] += d        # reverse: allow cancellation
                    return d
            self.it[u] += 1                            # dead end → advance pointer
        return 0

    def max_flow(self, s, t):
        flow = 0
        while self._bfs(s, t):                # build a level graph
            self.it = [0] * self.n
            while True:
                pushed = self._dfs(s, t, float('inf'))   # blocking flow
                if pushed == 0:
                    break
                flow += pushed
        return flow

# Edmonds–Karp (BFS shortest augmenting path) — simpler, O(V·E²)
def edmonds_karp(n, capacity, s, t):
    """capacity: n×n matrix of residual capacities (mutated in place)."""
    flow = 0
    while True:
        parent = [-1] * n; parent[s] = s
        q = deque([s])
        while q:                              # BFS for an augmenting path
            u = q.popleft()
            for v in range(n):
                if parent[v] == -1 and capacity[u][v] > 0:
                    parent[v] = u
                    if v == t:
                        q.clear(); break
                    q.append(v)
        if parent[t] == -1:
            break                             # no augmenting path → done
        bottleneck, v = float('inf'), t
        while v != s:                         # find the bottleneck residual
            bottleneck = min(bottleneck, capacity[parent[v]][v]); v = parent[v]
        v = t
        while v != s:                         # update residuals along the path
            capacity[parent[v]][v] -= bottleneck
            capacity[v][parent[v]] += bottleneck   # residual reverse edge
            v = parent[v]
        flow += bottleneck
    return flow
```

### 4.5 Python tricks & gotchas

| Pattern / pitfall | Note |
|---|---|
| Deep DFS hits the **recursion limit** (~1000) ⚠️ | Tarjan/SCC on big graphs: raise `sys.setrecursionlimit` or iterate |
| **Reverse edge with capacity 0** for every flow edge | the residual reverse edge enables cancellation; `eid ^ 1` pairs them |
| Skip the **parent edge** in undirected bridge DFS ⚠️ | else every tree edge looks like it has a back edge |
| **Multi-edges / parallel edges** ⚠️ | a duplicated edge to the parent is NOT a bridge — count by edge id, not vertex |
| Articulation **root** is special | root is a cut vertex iff it has **≥2** DFS children |
| Bridge uses **`>`**, articulation uses **`≥`** | `low[v] > disc[u]` (bridge) vs `low[v] ≥ disc[u]` (AP) |
| Dinic blocking flow needs the **iterator pointer `it[u]`** | skips saturated/dead edges so each is tried once per phase |
| Kosaraju order = **finish-time** (post-order), processed **reversed** | not discovery order |
| Float capacities | prefer **integer** capacities; Ford–Fulkerson may not terminate on irrationals |

---

## 5. Complexity Analysis

| Algorithm | Time | Space | Notes |
|---|---|---|---|
| Kosaraju SCC | **O(V + E)** | O(V + E) | two DFS passes + transpose |
| Tarjan SCC | **O(V + E)** | O(V + E) | single DFS, low-link |
| Bridges / articulation points | **O(V + E)** | O(V + E) | one DFS, low-link |
| Ford–Fulkerson (DFS) | O(E · \|f*\|) | O(V + E) | integer caps; value-dependent |
| Edmonds–Karp (BFS) | **O(V · E²)** | O(V + E) | shortest augmenting path |
| Dinic (general) | **O(V² · E)** | O(V + E) | level graph + blocking flow |
| Dinic (unit caps / bipartite) | **O(E · √V)** | O(V + E) | matches Hopcroft–Karp |
| Bipartite matching via flow | O(E · √V) | O(V + E) | unit-capacity Dinic |

**Why those bounds hold (reasoning):**
- **SCC = O(V+E):** both algorithms touch each vertex and edge a constant number of times — Kosaraju does two full DFS passes plus a transpose build (all linear); Tarjan does one DFS, with `low` updates O(1) per edge. (See §11.1.)
- **Bridges/AP = O(V+E):** a single DFS with O(1) work per edge for the `low` minimization.
- **Edmonds–Karp = O(V·E²):** BFS finds the **shortest** augmenting path, and the shortest-path distance from `s` to any vertex is **non-decreasing** across augmentations and **strictly increases** at least every `E` augmentations; there are O(V·E) augmentations, each an O(E) BFS (§11.2).
- **Dinic = O(V²·E):** there are O(V) **phases** (the level-graph distance to `t` strictly increases each phase), and each phase's **blocking flow** costs O(V·E); on unit-capacity graphs the phase count drops to O(√E) giving **O(E·√V)**.

---

## 6. Dry Runs

### 6.1 Tarjan SCC on `1→2→3→1, 3→4, 4→5→6→4, 6→7`
```
DFS from 1: disc/low assigned as visited
  reach the cycle 1-2-3: back edge 3→1 sets low[3]=low[2]=low[1]=disc[1]
  3→4 (tree): explore 4-5-6 cycle: back edge 6→4 sets low[6]=low[5]=low[4]=disc[4]
  6→7 (tree): 7 has no out-edges with on-stack targets → low[7]=disc[7]
finish 7: low[7]==disc[7] → SCC {7}
finish 6,5,4: low[4]==disc[4] → pop down to 4 → SCC {4,5,6}
finish 3,2,1: low[1]==disc[1] → pop down to 1 → SCC {1,2,3}
SCCs = {7}, {4,5,6}, {1,2,3}   (reverse-topological order of the condensation)
```

### 6.2 Bridges on "two triangles joined by an edge"
```
graph: triangle (a,b,c) — edge (c,d) — triangle (d,e,f)
DFS a→b→c (cycle: back edge c→a) : low[c] ≤ disc[a] inside the triangle → no bridges there
c→d (tree): low[d] computed from triangle d-e-f (back edges) → low[d] = disc[d]
test edge (c,d): low[d] > disc[c]?  YES → (c,d) is the ONLY bridge
articulation points: c and d (each joins a triangle to the bridge) are cut vertices
```

### 6.3 Edmonds–Karp on a small network
```
edges (cap):  s→a:3, s→b:2, a→b:1, a→t:2, b→t:3
BFS path 1: s→a→t bottleneck 2 → flow 2 (a→t saturated)
BFS path 2: s→a→b→t bottleneck min(3-2, 1, 3)=1 → flow 3 (a→b saturated)
BFS path 3: s→b→t bottleneck min(2, 3-1)=2 → flow 5 (s→b saturated)
no more s→t path with positive residual → MAX FLOW = 5
min cut: saturated edges crossing the s-reachable set total 5 ✓
```

---

## 7. Patterns Recognition

### 7.1 Which advanced-graph tool?

| You need… | Tool |
|---|---|
| Maximal mutually-reachable clusters in a **directed** graph | **SCC** (Tarjan / Kosaraju) |
| Run DAG DP / topo order on a graph **with cycles** | SCC → **condensation** (a DAG) |
| Decide a **2-SAT** formula | SCC on the implication graph (`x` & `¬x` same SCC ⇒ UNSAT) |
| Single edges whose loss disconnects (undirected) | **bridges** |
| Single vertices whose loss disconnects (undirected) | **articulation points** |
| 2-edge / 2-vertex **connectivity**, biconnected components | low-link DFS |
| Max throughput **source→sink** | **max-flow** |
| Cheapest set of edges to **separate** s from t | **min-cut** (= max-flow) |
| **Bipartite matching** / assignment | unit-capacity **max-flow** (Dinic) / Hopcroft–Karp |
| **Min vertex cover / max independent set** on bipartite | König's theorem (via matching) |
| Partition / segmentation with "cut cost" | **min-cut** modeling |

### 7.2 Keywords & hidden clues
- "**mutually reachable**", "**cycle of dependencies**", "**collapse cycles**", "**2-SAT**", "**implications**" → **SCC**.
- "**critical connection**", "**single point of failure**", "**network splits if this edge/router fails**", "**redundant edges**" → **bridges / articulation points**.
- "**maximum number of … that can be routed/assigned simultaneously**", "**capacities**", "**bottleneck throughput**" → **max-flow**.
- "**minimum cost/edges to disconnect / separate / isolate**", "**minimum number of cuts**" → **min-cut** (compute via max-flow).
- "**match X to Y, each used once**", "**maximum assignment**", "**maximum set of disjoint pairs**" → **bipartite matching** (flow).
- *Anti-signal:* plain reachability/components → BFS/DFS (18–19); shortest path with weights → Dijkstra/Bellman–Ford (22); MST → Kruskal/Prim (23). Min-cost-max-flow needs **Bellman–Ford/SPFA-augmented** flow, beyond plain Dinic.

### 7.3 The golden advanced-graph rules
> **Decompose, then optimize.** For directed structure, find **SCCs** (Tarjan: one DFS, `low[u]==disc[u]` marks a root) and reason on the acyclic **condensation**. For undirected fragility, the **low-link** test gives bridges (`low[v] > disc[u]`) and articulation points (`low[v] ≥ disc[u]`, root needs ≥2 children). For routing, push flow along **augmenting paths** in the **residual graph** until none remain — the value equals the **min cut**. Use **Dinic** as the default flow engine; reduce matching/partitioning problems to flow.

---

## 8. Interview Mastery

### 8.1 Frequently asked questions
- **Critical Connections in a Network** (LeetCode 1192) — bridges via low-link.
- **Number of SCCs / condensation** — Tarjan or Kosaraju; then DAG processing.
- **Course Schedule with cycles**, **Redundant Connection II** — cycle/structure analysis adjacent to SCC.
- **Maximum Bipartite Matching / job assignment** — unit-capacity flow.
- **Minimum cut to disconnect / separation problems** — max-flow min-cut.
- **2-SAT feasibility** — SCC on the implication graph.

### 8.2 Follow-up questions to anticipate
- "**Kosaraju vs Tarjan**?" → both O(V+E); Tarjan is one pass (no transpose), Kosaraju is conceptually simpler (two DFS + reverse).
- "Why does Kosaraju use **finish times**?" → the max-finish vertex is in a source SCC of the condensation; the transpose makes it a sink so DFS can't escape it.
- "Bridge vs articulation **condition**?" → `low[v] > disc[u]` (bridge) vs `low[v] ≥ disc[u]` (AP); explain the root special case.
- "Why **residual reverse edges**?" → to **undo** suboptimal earlier routing; without them, greedy augmenting can get stuck below optimum.
- "Prove **max-flow = min-cut**." → weak duality (any flow ≤ any cut) + the reachable set in the final residual graph gives an equal cut.
- "**Edmonds–Karp vs Dinic** complexity?" → O(V·E²) vs O(V²·E); Dinic is much faster in practice and O(E·√V) for unit caps.

### 8.3 Edge cases to handle proactively
- **Disconnected** graphs (loop over all start vertices for SCC/bridges).
- **Self-loops and parallel edges** (self-loops never affect bridges; parallel edges to the parent are not bridges).
- **Single vertex / single edge** graphs; a graph that is already a DAG (every SCC is a singleton).
- **Zero-capacity** edges, **multiple edges** between the same pair (sum capacities or keep separate residuals).
- **No `s→t` path at all** (max flow 0; the trivial cut).
- **Recursion depth** on long chains (iterative or raised limit).

### 8.4 Traps & common mistakes

| Mistake | Fix |
|---|---|
| Treating the **parent edge** as a back edge | skip `v == parent` (handle multi-edges by edge id) |
| Using **`≥`** for bridges or **`>`** for articulation | bridge: `low[v] > disc[u]`; AP: `low[v] ≥ disc[u]` |
| Forgetting the articulation **root rule** | root is a cut vertex iff ≥2 DFS children |
| Omitting the **residual reverse edge** in flow | every flow edge needs a 0-capacity reverse for cancellation |
| Kosaraju in **discovery** order | use **finish-time** order, processed in reverse |
| Recursion limit on big SCC graphs | raise `sys.setrecursionlimit` or go iterative |
| Assuming Ford–Fulkerson always terminates | true for **integer** caps; use BFS (Edmonds–Karp) for a polynomial guarantee |
| Using plain max-flow for **min-cost** flow | min-cost-max-flow needs Bellman–Ford/SPFA augmentation |

### 8.5 Phrases that score points
- "I'll run **Tarjan** in one DFS; when `low[u] == disc[u]` I pop the stack to extract an SCC, then I can treat the **condensation as a DAG**."
- "An edge is a **bridge** exactly when its child subtree has no back edge above the parent, i.e. `low[v] > disc[u]`."
- "I'll model this as a **flow network** and run **Dinic**; the answer is the max flow, which by **max-flow min-cut** equals the cheapest separating cut."
- "Bipartite matching is **unit-capacity** flow, so Dinic runs in **O(E·√V)** — equivalent to Hopcroft–Karp."

---

## 9. Variations (Beyond the Basics)

### 9.1 SCC applications
**2-SAT** (build the implication graph from clauses; satisfiable iff no variable shares an SCC with its negation; the SCC topological order gives an assignment). **Condensation DP** (longest path / reachability on the DAG of SCCs). **Kernelization** of cyclic dependency graphs into a clean DAG you can topologically sort (Topic 20).

### 9.2 Biconnected components & 2-edge-connectivity
The same low-link DFS yields **biconnected components** (maximal subgraphs with no articulation point) and **2-edge-connected components** (no bridge). Useful for redundancy planning and for building the **block-cut tree**, which represents how biconnected blocks attach at articulation points.

### 9.3 Flow variants
- **Multi-source / multi-sink:** add a **super-source** connected to all sources and a **super-sink** from all sinks (with appropriate capacities), then run a single max-flow.
- **Vertex capacities:** split each capacitated vertex `v` into `v_in → v_out` with an edge of that capacity; route all in-edges to `v_in` and out-edges from `v_out`.
- **Edge-disjoint paths:** unit-capacity edges; the max flow equals the number of edge-disjoint `s→t` paths (Menger's theorem).
- **Min-cost max-flow:** add per-unit costs and augment along **shortest (cheapest)** paths via Bellman–Ford/SPFA or Johnson's potentials — solves assignment/transportation problems.

### 9.4 Bipartite matching and König's theorem
Maximum bipartite matching = max flow on a unit-capacity `s → L → R → t` network (or **Hopcroft–Karp** directly, also O(E·√V)). **König's theorem**: in a bipartite graph, **max matching = min vertex cover**, and **max independent set = V − max matching** — a bridge from flow to combinatorial optimization.

### 9.5 Global min-cut (no fixed s, t)
The **Stoer–Wagner** algorithm finds the minimum cut over **all** vertex pairs in O(V³) without flow, by repeatedly merging the "most tightly connected" vertex — used when you want the cheapest way to split a graph into two parts regardless of endpoints.

### 9.6 Connectivity & Euler tours (related structural results)
**Edge/vertex connectivity** (the minimum edges/vertices to disconnect a graph) reduce to repeated min-cuts. **Eulerian path/circuit** (use every edge once) exists under degree conditions and is found with **Hierholzer's algorithm** in O(E) — a different "use the whole graph" structural problem in the same family.

### 9.7 Trade-offs at a glance

| Want | Choose |
|---|---|
| SCCs in one pass, no transpose | **Tarjan** |
| SCCs, simplest to reason about | **Kosaraju** (two DFS + transpose) |
| Cut edges / cut vertices | **low-link DFS** (bridges / articulation points) |
| Max throughput / general flow | **Dinic** (default), Edmonds–Karp (simple) |
| Bipartite matching | unit-cap **Dinic** / **Hopcroft–Karp** (both O(E·√V)) |
| Cheapest flow of a given value | **min-cost max-flow** (SPFA/Bellman–Ford augment) |
| Global min cut (any s,t) | **Stoer–Wagner** (O(V³)) |
| Use every edge once | **Hierholzer** (Eulerian, O(E)) |

---

## 10. Connections

```
ADVANCED GRAPH ALGORITHMS (Topic 34) ── decompose structure & route capacity ──┐
   │                                                                            │
   ├── built on DFS (19) low-link & finish times, and BFS (18) layering         │
   │                                                                            │
   ├── SCC → CONDENSATION is a DAG → Topological Sort (20) / DAG DP (24) / 2-SAT │
   │                                                                            │
   ├── bridges/articulation = connectivity cousins of Union-Find (21)           │
   │                                                                            │
   ├── MAX-FLOW = MIN-CUT ← duality; bipartite matching → König / assignment     │
   │                                                                            │
   └── min-cost max-flow reuses Shortest Paths (22: Bellman–Ford/SPFA) to augment
```

**Mantra:** *Collapse directed cycles into SCCs and the rest is a DAG. The low-link DFS exposes the single points of failure (`low[v] > disc[u]` = bridge). To optimize routing, push flow along augmenting paths in the residual graph until none remain — and the value you reach is exactly the minimum cut.*

---

## 11. Mathematical Foundation

### 11.1 Why Kosaraju is correct (the finish-time / condensation argument)
Let the **condensation** `C` (one node per SCC) be a DAG. **Lemma:** in the first DFS on `G`, the SCC containing the vertex with the **largest finish time** is a **source** of `C` (no incoming condensation edges). *Proof:* if SCC `X` had an edge from another SCC `Y` (`Y→X` in `C`), one shows the maximum finish time in `Y` exceeds that in `X` (a property of DFS finish times across a DAG edge: `f(Y) > f(X)` for `Y→X`), contradicting `X` holding the global max. Now in the **transpose** `Gᵀ`, every condensation edge reverses, so a **source** of `C` becomes a **sink** in `Cᵀ`: a DFS in `Gᵀ` started at the max-finish vertex stays **inside** its SCC (it cannot leave a sink), collecting exactly that SCC. Removing it and repeating in decreasing finish order peels SCCs one at a time in reverse-topological order. Each pass is linear ⇒ **O(V+E)**. ∎ (Tarjan's correctness is the dual statement: `low[u]==disc[u]` certifies that nothing in `u`'s subtree can reach an ancestor, so `u` roots a maximal mutually-reachable block.)

### 11.2 Why Edmonds–Karp is O(V·E²)
Augment along **shortest** (fewest-edge) `s→t` paths via BFS. **Claim 1:** the BFS distance `dist_s(v)` from `s` in the residual graph is **non-decreasing** over augmentations (a saturated forward edge can only return as a reverse edge that does not create shorter paths). **Claim 2:** each edge can be a **bottleneck** (saturated) at most O(V) times, because between two saturations of the same edge the distance from `s` to one of its endpoints must increase by ≥ 2, and distances are bounded by `V`. With `E` edges each saturated O(V) times, there are **O(V·E)** augmentations; each costs an **O(E)** BFS ⇒ **O(V·E²)** total — a bound **independent of capacities**. ∎

### 11.3 Max-flow min-cut theorem (the three equivalent statements)
For a flow `f` in network `G`, the following are equivalent:
1. `f` is a **maximum** flow.
2. The residual graph `G_f` contains **no augmenting path** (`t` unreachable from `s`).
3. `|f| = cap(S, T)` for **some** cut `(S, T)`.

*Proof of (2)⇒(3):* when no augmenting path exists, let `S =` {vertices reachable from `s` in `G_f`} and `T = V∖S` (so `t∈T`). Every edge from `S` to `T` is **saturated** (else its residual would extend reachability into `T`), and every edge from `T` to `S` carries **zero** flow (else a residual reverse edge would reach `S`). Hence the net flow across the cut equals the **full capacity** of `S→T` edges: `|f| = cap(S,T)`. Combined with **weak duality** — for *any* flow and *any* cut, `|f| ≤ cap(S,T)` (flow across the cut can't exceed its capacity) — equality means `f` is maximum and `(S,T)` is minimum. (1)⇔(2) is immediate: an augmenting path would increase `|f|`, so maximality ⇔ no augmenting path. ∎ This duality is what lets you **compute a min cut by running a max-flow** and reading off the residual-reachable set.

### 11.4 Why bridges use `low[v] > disc[u]` (and AP uses `≥`)
In an undirected DFS, `low[v]` is the smallest discovery time reachable from `v`'s subtree using subtree tree edges and **back edges** (not the parent edge). **Bridge:** edge `(u,v)` (v a tree child) is a bridge iff **no** vertex in `v`'s subtree has a back edge to `u` **or an ancestor of `u`** — formally `low[v] > disc[u]`: the subtree's lowest reachable time is *strictly deeper* than `u`, so the only route out of the subtree is through `(u,v)`; cutting it disconnects the subtree. If instead `low[v] ≤ disc[u]`, a back edge bypasses `(u,v)`, so it's redundant. **Articulation point:** a non-root `u` is a cut vertex iff some child `v` has `low[v] ≥ disc[u]` — the subtree can reach **at best** `u` itself but not strictly above it, so removing `u` severs that subtree from the rest. The `>` vs `≥` difference is exactly the distinction between "can't reach above the *edge*'s top" and "can't reach above the *vertex*". The **root** is a special case (it has no parent), so it's a cut vertex iff it spawned ≥2 independent DFS subtrees. ∎

---

## 12. Problem-Solving Framework

```
STEP 1 — WHAT KIND OF ADVANCED-GRAPH QUESTION IS IT?
   directed mutual reachability / cycles to collapse / 2-SAT → SCC.
   undirected single points of failure / redundancy           → bridges & articulation.
   max throughput / assignment / "cut to separate"            → max-flow / min-cut.

STEP 2 — PICK THE ALGORITHM
   SCC: Tarjan (one DFS, low-link) or Kosaraju (two DFS + transpose).
   bridges/AP: one undirected DFS with disc[] and low[].
   flow: Dinic (default) or Edmonds–Karp (simple); model the network first.

STEP 3 — MODEL CAREFULLY (for flow especially)
   define s and t; capacities; split vertex caps (v_in→v_out);
   super-source/sink for multi-source; unit caps for matching/edge-disjoint paths.

STEP 4 — RUN, THEN READ THE STRUCTURE
   SCC → build the condensation DAG, then topo-DP/2-SAT.
   flow → max flow value; min cut = residual-reachable set from s.
   bridges/AP → list cut edges/vertices; build block-cut tree if needed.

STEP 5 — VERIFY & EDGE-CASE
   disconnected graphs, self-loops/parallel edges, integer capacities,
   recursion depth, no s→t path, single vertex. Confirm the complexity.
```

---

## 13. Practice Problems

### Easy
1. **Number of Provinces / Connected Components (warm-up).** *Why here:* baseline DFS/Union-Find before directed structure. *Key insight:* undirected components prepare you for SCCs.
2. **Find if Path Exists in Graph.** *Why here:* reachability primitive. *Key insight:* BFS/DFS underlies every algorithm here.
3. **Course Schedule (cycle detection).** *Why here:* a cycle is the seed of an SCC. *Key insight:* a non-trivial SCC ⇒ a cycle ⇒ no topological order.
4. **Mother Vertex (a vertex that reaches all).** *Why here:* gentle SCC/condensation idea. *Key insight:* the last-finished vertex's SCC is the unique source if a mother vertex exists.

### Medium
5. **Critical Connections in a Network (bridges).** *Why here:* the canonical low-link problem. *Key insight:* edge `(u,v)` is a bridge iff `low[v] > disc[u]`.
6. **Articulation Points.** *Why here:* the vertex version of low-link. *Key insight:* `low[v] ≥ disc[u]` for non-roots; root needs ≥2 children.
7. **Number of Strongly Connected Components / Condensation.** *Why here:* Tarjan/Kosaraju end-to-end. *Key insight:* collapse SCCs, then the rest is a DAG.
8. **Maximum Bipartite Matching.** *Why here:* the entry point to flow. *Key insight:* unit-capacity `s→L→R→t`; max flow = max matching.
9. **2-SAT (e.g., satisfiability of clauses).** *Why here:* SCC on the implication graph. *Key insight:* unsatisfiable iff `x` and `¬x` share an SCC.

### Hard
10. **Maximum Flow / Minimum Cut (general network).** *Why here:* Dinic end-to-end. *Key insight:* augment in the residual graph; min cut = residual-reachable set from `s`.
11. **Image Segmentation / Project Selection (min-cut modeling).** *Why here:* reduction to min-cut. *Key insight:* model gains/penalties as `s`/`t` edges; the min cut partitions optimally.
12. **Minimum Cost to Connect/Assign (min-cost max-flow).** *Why here:* costs on top of capacities. *Key insight:* augment along **cheapest** paths (Bellman–Ford/SPFA).
13. **Re-rooting / Block-Cut Tree problems.** *Why here:* combine articulation analysis with tree DP. *Key insight:* contract biconnected blocks; reason on the block-cut tree.
14. **Eulerian Path/Circuit (Reconstruct Itinerary).** *Why here:* a "use every edge" structural problem. *Key insight:* Hierholzer's algorithm in O(E) under degree conditions.

**Difficulty progression:** Easy = reachability and cycle detection (the seeds of SCC) → Medium = bridges/articulation via low-link, full SCC decomposition, bipartite matching, and 2-SAT → Hard = general max-flow/min-cut, min-cut modeling, min-cost flow, block-cut-tree DP, and Eulerian tours.

---

## 14. Revision Notes

### ⏱️ 1-Minute Revision
- **SCC** = maximal mutually-reachable set (directed). **Tarjan** (one DFS, `low[u]==disc[u]` ⇒ SCC root) or **Kosaraju** (two DFS + transpose). Both **O(V+E)**. Condensation is a **DAG**.
- **Bridge** iff `low[v] > disc[u]`; **articulation point** iff `low[v] ≥ disc[u]` (root: ≥2 DFS children). One DFS, **O(V+E)**.
- **Max-flow = min-cut.** Augment along residual `s→t` paths until none remain. **Dinic** is the default engine.
- Reduce **matching / separation / assignment** problems to flow.

### ⏳ 5-Minute Revision
- **Tarjan:** DFS, keep `disc`, `low`, an on-stack list; `low[u]=min(low children, disc of on-stack neighbors)`; `low[u]==disc[u]` pops one SCC.
- **Kosaraju:** DFS push by **finish time**; transpose; DFS in **reverse finish order** → each tree = one SCC.
- **Condensation** → topological order → DAG DP / **2-SAT** (`x` & `¬x` same SCC ⇒ UNSAT).
- **Bridges/AP:** undirected DFS, skip the **parent edge**; `low[v] > disc[u]` bridge, `low[v] ≥ disc[u]` AP; root special-cased; parallel edges to parent aren't bridges.
- **Flow:** residual graph has forward `cap−f` and **reverse `f`** (cancellation). **Edmonds–Karp** = BFS shortest path, O(V·E²); **Dinic** = level graph + blocking flow, O(V²·E), **O(E·√V)** for unit caps / bipartite.
- **Min cut** from the final residual: `S` = vertices reachable from `s`; saturated `S→T` edges = the cut, capacity = max flow.
- **Modeling:** super-source/sink (multi-source), split vertices for vertex caps, unit caps for matching/edge-disjoint paths; **min-cost** flow augments along cheapest paths.
- **Traps:** parent edge as back edge; `>` vs `≥`; root rule; missing reverse edges; recursion depth; Ford–Fulkerson non-termination on irrationals.

### 🎯 Interview Cheat Sheet

| Situation | Say / Do |
|---|---|
| Directed mutual reachability / collapse cycles | **SCC** (Tarjan one pass; condensation is a DAG). |
| 2-SAT feasibility | SCC on implication graph; `x` & `¬x` same SCC ⇒ UNSAT. |
| Cut edges (network splits if edge fails) | **bridges**: `low[v] > disc[u]`. |
| Cut vertices (router outage splits LAN) | **articulation points**: `low[v] ≥ disc[u]`; root ≥2 children. |
| Max throughput s→t | **Dinic** max-flow. |
| Cheapest edges to separate s from t | **min-cut** = max-flow value (residual-reachable set). |
| Assign / match each once | unit-capacity flow / **Hopcroft–Karp** (O(E·√V)). |
| Min vertex cover / max independent set (bipartite) | **König** via matching. |
| Costs on routing | **min-cost max-flow** (SPFA/Bellman–Ford augment). |
| Use every edge once | **Eulerian** path via Hierholzer (O(E)). |

**Golden rules:**
1. **SCC then condensation**: collapse directed cycles and treat the rest as a DAG (Tarjan: `low[u]==disc[u]` marks a root).
2. **Low-link DFS** finds fragility: **bridge** `low[v] > disc[u]`, **articulation** `low[v] ≥ disc[u]` (root needs ≥2 children).
3. **Augment in the residual graph** (with reverse edges) until no `s→t` path remains; that flow value **is** the min cut.
4. **Dinic** is the default flow engine — O(V²·E) general, **O(E·√V)** for matching/unit caps.
5. **Reduce to flow**: matching, edge-disjoint paths, vertex caps, project selection, and segmentation are all flow/min-cut in disguise.

---

*End of Topic 34 — Advanced Graph Algorithms. Type `CONTINUE` for Topic 35 — String Algorithms: pattern matching with KMP (failure function), the Z-function, Rabin–Karp rolling hashes, Manacher's algorithm for palindromes, and a tour of suffix structures.*
